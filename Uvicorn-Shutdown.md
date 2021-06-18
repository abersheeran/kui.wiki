```python

    origin_shutdown = uvicorn.Server.shutdown

    class Server(uvicorn.Server):
        async def shutdown(self, sockets=None):
            # Uvicorn 默认会先等待 Connections 断开，再等待工作任务结束
            # 但对于长连接来说，首先需要结束工作任务，才能断开连接。
            for task in self.server_state.tasks:
                task.cancel()
            return await origin_shutdown(self, sockets=sockets)

    uvicorn.Server.shutdown = Server.shutdown
```