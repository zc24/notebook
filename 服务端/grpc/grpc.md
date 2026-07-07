# Go gRPC

> 一份面向 grpc-go 工程实践的笔记，梳理一次 RPC 调用中 `context` 的超时 / 取消如何在 client 与 server 之间传播，以及 metadata / header / trailer 三类"带外数据"的方向、时机与用法。整理自 [grpc-go](https://github.com/grpc/grpc-go) 与 [gRPC 官方文档](https://grpc.io/docs/)。

## 目录

- [Go gRPC](#go-grpc)
  - [目录](#目录)
  - [一、Deadline 与超时传播](#一deadline-与超时传播)
    - [1.1 Client 设置的 ctx 超时，Server 能读到吗](#11-client-设置的-ctx-超时server-能读到吗)
    - [1.2 Deadline 是怎么传到 Server 的](#12-deadline-是怎么传到-server-的)
    - [1.3 Server 怎么理解 Client 的超时时间](#13-server-怎么理解-client-的超时时间)
  - [二、Cancel 与取消传播](#二cancel-与取消传播)
    - [2.1 区分 Client 超时取消与主动 cancel](#21-区分-client-超时取消与主动-cancel)
      - [补充：如何在应用层精确区分取消原因](#补充如何在应用层精确区分取消原因)
    - [2.2 Server 主动 cancel ctx，Client 能感知吗](#22-server-主动-cancel-ctxclient-能感知吗)
  - [三、Metadata、Header、Trailer](#三metadataheadertrailer)
    - [3.1 三者的区别](#31-三者的区别)
    - [3.2 metadata.FromIncomingContext](#32-metadatafromincomingcontext)
    - [3.3 grpc.Header](#33-grpcheader)
    - [3.4 grpc.Trailer](#34-grpctrailer)
    - [3.5 Header 和 Trailer 内容一样吗](#35-header-和-trailer-内容一样吗)
    - [3.6 Streaming RPC 中读取 Header 和 Trailer](#36-streaming-rpc-中读取-header-和-trailer)
  - [四、使用建议](#四使用建议)
  - [参考资料](#参考资料)

---

## 一、Deadline 与超时传播

### 1.1 Client 设置的 ctx 超时，Server 能读到吗

可以。client 调用 RPC 时，如果使用 `context.WithTimeout` 或 `context.WithDeadline` 设置了超时，grpc-go 会把 deadline 信息自动传播到 server。

client:

```go
ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()

resp, err := client.Foo(ctx, req)
```

server:

```go
func (s *Server) Foo(ctx context.Context, req *pb.Req) (*pb.Resp, error) {
    deadline, ok := ctx.Deadline()
    if ok {
        fmt.Println("deadline:", deadline)
        fmt.Println("remaining:", time.Until(deadline))
    } else {
        fmt.Println("client did not set deadline")
    }

    return &pb.Resp{}, nil
}
```

流式 RPC 中用：

```go
ctx := stream.Context()
deadline, ok := ctx.Deadline()
```

### 1.2 Deadline 是怎么传到 Server 的

gRPC 不会把 deadline 当成普通业务 metadata 传递，而是通过协议内部 header 传递，通常是：

```text
grpc-timeout: 3S
```

`grpc-timeout` 的值是「数字 + 单位」，单位是单个 ASCII 字符：`H`(小时) `M`(分钟) `S`(秒) `m`(毫秒) `u`(微秒) `n`(纳秒)。所以下文的 `2900m` 表示 2900 毫秒，而不是分钟。

server 收到后，grpc-go 会解析这个内部 header，然后构造 handler 里的 `ctx`。业务代码应该通过 `ctx.Deadline()` 读取，而不是从 metadata 里读 `grpc-timeout`。

`grpc-timeout` 会被 grpc-go 框架消费掉，不会放进 incoming metadata，所以下面这样读不到：

```go
md, _ := metadata.FromIncomingContext(ctx)
fmt.Println(md.Get("grpc-timeout")) // 空，框架已经消费掉了
```

推荐方式：

```go
deadline, ok := ctx.Deadline()
```

### 1.3 Server 怎么理解 Client 的超时时间

client 传过去的不是"绝对到期时间点"，而是一个相对超时时长。

大致过程：

```text
T0:       client 创建 ctx，timeout = 3s
T0+100ms: grpc client 准备发送请求，计算当前剩余时间，比如 2.9s
          发送 grpc-timeout: 2900m

T0+200ms: server 收到请求
          server 解析 grpc-timeout: 2900m
          server 设置自己的 ctx deadline = server 当前时间 + 2.9s
```

server 不知道网络传输具体花了多久，它只是使用 client 发来的剩余超时时长，在 server 本地重新计算一个 deadline。

所以：

- `ctx.Deadline()` 是 server 本地重新计算出来的时间点
- 它不是 client 机器上的原始绝对 deadline
- 如果 client deadline 到期，client 仍会取消 RPC，server 通常会通过 `ctx.Done()` 感知到

---

## 二、Cancel 与取消传播

### 2.1 区分 Client 超时取消与主动 cancel

client 侧通常可以区分：

```go
_, err := client.Foo(ctx, req)

st, _ := status.FromError(err)
switch st.Code() {
case codes.DeadlineExceeded:
    // client ctx 超时
case codes.Canceled:
    // 调用方主动 cancel，或上游 ctx 被取消
}
```

server 侧只能部分区分，不能 100% 判断 client 的真实取消原因：

```go
select {
case <-ctx.Done():
    switch ctx.Err() {
    case context.DeadlineExceeded:
        // server 侧这个 ctx 的 deadline 到了
    case context.Canceled:
        // RPC 被取消，可能是 client 主动 cancel，
        // 也可能是 client 超时后取消 stream，
        // 也可能是连接断开
    }
}
```

结论：

```text
ctx.Err() == context.DeadlineExceeded
=> server 本地 deadline 计时器到期

ctx.Err() == context.Canceled
=> RPC 被取消，但不能可靠区分是主动 cancel 还是 client 超时 cancel
```

#### 补充：如何在应用层精确区分取消原因

gRPC 协议层本身无法让 server 区分 client 的取消到底是超时还是主动 cancel，因为两者到达 server 的都是同一个信号（HTTP/2 RST_STREAM / context.Canceled）。如果业务上需要区分，就得在应用层补充信息。

**方案一：在 metadata 中提前声明 deadline**

```go
// client 侧：把自己的超时时间通过 metadata 告诉 server
md := metadata.Pairs("x-client-deadline-ms", "3000")
ctx = metadata.NewOutgoingContext(ctx, md)

resp, err := client.Foo(ctx, req)
```

```go
// server 侧：收到 cancel 时，对比 client 声明的 deadline 和实际耗时
md, _ := metadata.FromIncomingContext(ctx)
clientDeadline := md.Get("x-client-deadline-ms") // "3000"

// 如果从 RPC 开始到 ctx.Done() 的时间 ≈ clientDeadline
// → 大概率是 client 超时
// 如果远小于 clientDeadline
// → 大概率是主动 cancel
```

**方案二：主动取消前发一个业务信号（streaming 场景）**

```go
// client streaming 中，主动 cancel 前先发一个消息表明意图
stream.Send(&Request{
    Type: "CANCEL",
    Reason: "user_abort",
})
// 然后再 cancel
cancel()
```

**方案三：用独立 RPC 通知**

```go
// client 主动取消时，额外调一个接口告知 server
cancel()
client.NotifyCancel(bgCtx, &CancelReq{RequestId: id, Reason: "user_abort"})
```

### 2.2 Server 主动 cancel ctx，Client 能感知吗

不能直接感知。

server 如果只是取消自己派生出来的 ctx：

```go
func (s *Server) Foo(ctx context.Context, req *pb.Req) (*pb.Resp, error) {
    childCtx, cancel := context.WithCancel(ctx)
    cancel()

    _ = childCtx
    return &pb.Resp{}, nil
}
```

这个 `cancel()` 只影响 server 进程内的 `childCtx`，不会传回 client。

server 如果想让 client 知道"服务端取消了本次 RPC"，应该通过 gRPC status 返回：

```go
func (s *Server) Foo(ctx context.Context, req *pb.Req) (*pb.Resp, error) {
    return nil, status.Error(codes.Canceled, "server canceled")
}
```

client:

```go
resp, err := client.Foo(ctx, req)
if err != nil {
    st, _ := status.FromError(err)
    fmt.Println(st.Code())    // Canceled
    fmt.Println(st.Message()) // server canceled
}
```

结论：

```text
server cancel 自己的 ctx        -> client 不知道
server return gRPC error/status -> client 能通过 err 知道
```

---

## 三、Metadata、Header、Trailer

### 3.1 三者的区别

"metadata" 和 "header" 在传输层是同一个东西（HTTP/2 header 帧），只是 gRPC API 的命名角度不同：

| 方向 | gRPC API 叫法 | 底层 |
|------|--------------|------|
| Client → Server | metadata | HTTP/2 请求头 |
| Server → Client（响应开始时） | Header | HTTP/2 响应头 |
| Server → Client（响应结束时） | Trailer | HTTP/2 trailer |

Client 侧只有 `metadata.NewOutgoingContext` 这一个入口，没有 `grpc.SendHeader` 之类的方法。`grpc.SendHeader` 和 `grpc.SetTrailer` 是 server 专用的。

它们都可以携带 `metadata.MD`，但方向和时机不同。

```text
client metadata.NewOutgoingContext()
        ↓
server metadata.FromIncomingContext(ctx)

server grpc.SetHeader(ctx, ...)
        ↓
client grpc.Header(&header)

server grpc.SetTrailer(ctx, ...)
        ↓
client grpc.Trailer(&trailer)
```

### 3.2 metadata.FromIncomingContext

server 用来读取 client 发来的 metadata。

client:

```go
md := metadata.Pairs("x-request-id", "abc")
ctx := metadata.NewOutgoingContext(context.Background(), md)

resp, err := client.Foo(ctx, req)
```

server:

```go
func (s *Server) Foo(ctx context.Context, req *pb.Req) (*pb.Resp, error) {
    md, _ := metadata.FromIncomingContext(ctx)
    fmt.Println(md.Get("x-request-id"))

    return &pb.Resp{}, nil
}
```

常见场景：

- `authorization`
- `x-request-id`
- trace id
- tenant id
- 灰度标记
- 来源服务

### 3.3 grpc.Header

`grpc.Header(&header)` 是 client 用来接收 server 响应开始时发送的 header metadata。

server:

```go
grpc.SetHeader(ctx, metadata.Pairs("x-server", "sdc-go"))
```

client:

```go
var header metadata.MD

resp, err := client.Foo(
    ctx,
    req,
    grpc.Header(&header),
)

fmt.Println(header.Get("x-server"))
```

适合放响应开始时就能确定的信息，比如：

- request id
- server version
- 认证结果
- 限流策略
- 服务端节点信息

### 3.4 grpc.Trailer

`grpc.Trailer(&trailer)` 是 client 用来接收 server 在 RPC 结束时发送的 trailer metadata。

server:

```go
grpc.SetTrailer(ctx, metadata.Pairs(
    "x-cost-ms", "123",
    "x-debug-id", "dbg-001",
))

return nil, status.Error(codes.Internal, "failed")
```

client:

```go
var trailer metadata.MD

resp, err := client.Foo(
    ctx,
    req,
    grpc.Trailer(&trailer),
)

fmt.Println(trailer.Get("x-debug-id"))
```

适合放 RPC 结束时才知道的信息，比如：

- 最终耗时
- 最终消耗量
- debug id
- 错误诊断信息
- 命中的下游服务
- 处理结果摘要

### 3.5 Header 和 Trailer 内容一样吗

不一样。Header 和 Trailer 是两批 metadata，只是类型都叫 `metadata.MD`。

```text
Header  = 响应开始时发送的 metadata
Trailer = RPC 结束时发送的 metadata
```

它们可以相同，也可以完全不同，取决于 server 怎么设置。

server:

```go
func (s *Server) Foo(ctx context.Context, req *pb.Req) (*pb.Resp, error) {
    grpc.SetHeader(ctx, metadata.Pairs(
        "x-request-id", "req-123",
        "x-server", "sdc-go",
    ))

    grpc.SetTrailer(ctx, metadata.Pairs(
        "x-cost-ms", "87",
        "x-debug-id", "dbg-456",
    ))

    return &pb.Resp{}, nil
}
```

client:

```go
var header metadata.MD
var trailer metadata.MD

resp, err := client.Foo(
    ctx,
    req,
    grpc.Header(&header),
    grpc.Trailer(&trailer),
)

fmt.Println(header.Get("x-request-id")) // req-123
fmt.Println(header.Get("x-cost-ms"))    // 空

fmt.Println(trailer.Get("x-debug-id"))  // dbg-456
```

### 3.6 Streaming RPC 中读取 Header 和 Trailer

流式 RPC 里 client 侧通常不使用 `grpc.Header(&header)` 和 `grpc.Trailer(&trailer)`，而是通过 stream 对象读取：

```go
stream, err := client.StreamFoo(ctx, req)
if err != nil {
    return err
}

header, err := stream.Header() // server header
if err != nil {
    return err
}

for {
    msg, err := stream.Recv()
    if err == io.EOF {
        break
    }
    if err != nil {
        return err
    }

    _ = msg
}

trailer := stream.Trailer() // server trailer，必须在流结束后（Recv 返回 io.EOF 或错误）才有效
```

注意：

- `stream.Header()` 会阻塞，直到收到 server 的响应 header（或流出错）
- `stream.Trailer()` 只有在流结束后调用才能拿到完整值，中途调用可能为空

---

## 四、使用建议

- deadline/timeout：用 `ctx.Deadline()` 读，不要从 metadata 里读 `grpc-timeout`
- client 传业务外的横切信息：用 metadata，比如 trace id、authorization、tenant id
- server 响应开始时就知道的信息：用 header
- server 响应结束时才知道的信息：用 trailer
- 真正业务数据：优先放 protobuf response message
- RPC 成功失败：用 gRPC status code/error 表达
- 自定义 metadata key 不要使用 `grpc-` 前缀，这是 gRPC 保留前缀

> **一句话**：deadline 走 `ctx`，横切信息走 metadata/header/trailer，业务数据走 protobuf message，成败走 status —— 各行其道，不要混用。

---

## 参考资料

- [gRPC 官方文档](https://grpc.io/docs/)
- [grpc-go — GitHub](https://github.com/grpc/grpc-go)
- [gRPC Metadata — grpc-go 文档](https://github.com/grpc/grpc-go/blob/master/Documentation/grpc-metadata.md)
- [gRPC over HTTP2 协议规范（含 grpc-timeout 定义）](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)
- [gRPC Status Codes](https://grpc.io/docs/guides/status-codes/)
- [Go context 包文档](https://pkg.go.dev/context)
