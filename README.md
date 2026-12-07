# Liso HTTP 服务器（计算机网络课程项目）

基于 CMU 15-441/641《Networking and the Internet》Project 1（A Web Server Called Liso）的 C 语言实现，使用 flex/bison 完成 HTTP/1.0 请求的词法与语法解析。

## 已实现内容

- **HTTP 请求解析器**：`src/lexer.l` + `src/parser.y`，依据 RFC 2616 从字节缓冲区解析出
  - 请求行：方法（method）、请求 URI、HTTP 版本
  - 任意数量的请求头（header name / value），通过 `realloc` 动态扩容
  - token、text、OWS（可选空白）等完整文法规则
- **TCP socket 编程**：`src/echo_server.c` / `src/echo_client.c`，基于 BSD socket 的连接、信号处理（SIGPIPE/SIGINT 等）与健壮关闭
- **CGI 守护进程**：`cgi/daemonize.c`
- **测试资源**：`samples/` 下 GET/HEAD/POST/pipeline 等原始请求样例，`static_site/` 静态站点

## 目录结构

```
src/        flex/bison 解析器、socket echo 服务端与客户端
include/    Request 结构体定义
cgi/        CGI 守护进程
samples/    原始 HTTP 请求样例
static_site/ 用于测试的静态网页
Makefile    构建规则
Dockerfile  容器化构建环境
```

## 构建与运行

使用 Docker（推荐，内置 flex/bison/gcc 环境）：

```bash
docker build -t liso:latest -f Dockerfile .
docker run -it -p 8888:15441 -v "$PWD":/home/project-1/ liso /bin/bash
make
```

也可在本地直接 `make`，依赖 `gcc`、`flex`、`bison`。
