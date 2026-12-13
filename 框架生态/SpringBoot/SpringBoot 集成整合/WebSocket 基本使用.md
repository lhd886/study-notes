# WebSocket 基本使用

## 一、基本配置

### 1. 导入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-websocket</artifactId>
</dependency>
```



### 2. Config配置类

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.server.standard.ServerEndpointExporter;

/**
 * WebSocket配置类，用于注册WebSocket的Bean
 */
@Configuration
public class WebSocketConfig {

    @Bean
    public ServerEndpointExporter serverEndpointExporter() {
        return new ServerEndpointExporter();
    }

}
```



### 3. 创建服务

```java
import org.springframework.stereotype.Component;
import javax.websocket.OnClose;
import javax.websocket.OnMessage;
import javax.websocket.OnOpen;
import javax.websocket.Session;
import javax.websocket.server.PathParam;
import javax.websocket.server.ServerEndpoint;
import java.util.Collection;
import java.util.HashMap;
import java.util.Map;

/**
 * WebSocket服务
 */
@Component
@ServerEndpoint("/ws/{sid}")
public class WebSocketServer {

    //存放会话对象
    private static Map<String, Session> sessionMap = new HashMap();

    /**
     * 连接建立成功调用的方法
     */
    @OnOpen
    public void onOpen(Session session, @PathParam("sid") String sid) {
        System.out.println("客户端：" + sid + "建立连接");
        sessionMap.put(sid, session);
    }

    /**
     * 收到客户端消息后调用的方法
     *
     * @param message 客户端发送过来的消息
     */
    @OnMessage
    public void onMessage(String message, @PathParam("sid") String sid) {
        System.out.println("收到来自客户端：" + sid + "的信息:" + message);
    }

    /**
     * 连接关闭调用的方法
     *
     * @param sid
     */
    @OnClose
    public void onClose(@PathParam("sid") String sid) {
        System.out.println("连接断开:" + sid);
        sessionMap.remove(sid);
    }

    /**
     * 群发
     *
     * @param message
     */
    public void sendToAllClient(String message) {
        Collection<Session> sessions = sessionMap.values();
        for (Session session : sessions) {
            try {
                //服务器向客户端发送消息
                session.getBasicRemote().sendText(message);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }

}
```



## 二、前端方法

### 1.   web.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>WebSocket测试</title>

    <script type="text/javascript">
        const socket = new WebSocket("ws://localhost:8090/ws/1");

        // Connection opened
        socket.addEventListener("open", function (event) {
            socket.send("Hello Server!");
        });

        // Listen for messages
        socket.addEventListener("message", function (event) {
            console.log("Message from server ", event.data);
            document.getElementById('get_text').value = event.data;
        });

        const sendMsg = () => {
            socket.send(document.getElementById('send_text').value )
        }
    </script>

</head>
<body>

<div id="sse">

    <input type="text" name="text" id="send_text">
    <button onclick="sendMsg()" id="btn_send">发送消息</button>
    <br>
    <button onclick="sendMsg()" id="btn_get">接受消息</button>
    <br>
    <textarea  id="get_text"></textarea>
</div>

</body>
<style>
    #btn_get{
        margin-top: 20px;
        margin-bottom: 10px;
    }

    #get_text{
        width: 245px;
        height: 150px;
    }

</style>
</html>
```



### 2. websocket.js

```js
class Socket {
    /**
     * 构造函数
     * @param {object} params 构造函数参数
     */
    constructor(params) {
        window.WebSocket = window.WebSocket || window.MozWebSocket;
        if (!window.WebSocket) { // 检测浏览器支持
            console.error('错误: 浏览器不支持websocket');
            return;
        }
        this.websocket = null;
        this.params = params;
        this.socketInit(params);
    }

    /**
     * 初始化socket
     * @param {string}   url     WebSocket服务器将响应的URL
     * @param {function} onopen  open事件的回调函数
     * @param {function} onclose close事件的回调函数
     * @param {function} onerror error事件的回调函数
     * @param {function} onclose close事件的回调函数
     * @param {boolean}  reconnect 是否启用断线重连 默认为false
     * @param {number}   timer   心跳周期 若为空或0则不启用
     */
    socketInit({
                   url, onopen, onmessage, onerror, onclose, reconnect = false, timer,
               }) {
        if (url !== undefined) {
            // 若不以wss?开头
            if (!/^wss?:\/\//.test(url)) {
                const { protocol } = window.location;
                // 则自动补上协议头
                url = protocol === 'http:' ? 'ws://' + url : 'wss://' + url;
            }
            try {
                this.websocket = new WebSocket(url);
                // 用于指定连接成功后的回调函数。
                this.websocket.onopen = (e) => {
                    console.log('连接成功', e);
                    if (timer > 0) {
                        this.heartCheck(timer);
                    }
                    if (typeof onopen === 'function') {
                        onopen(e);
                    }
                };
                // 用于指定当从服务器接受到信息时的回调函数。
                this.websocket.onmessage = (e) => {
                    console.log('接收数据', e);
                    onmessage(e.data);
                };
                // 用于指定连接关闭后的回调函数。
                this.websocket.onclose = (e) => {
                    console.log('连接关闭', e);
                    reconnect && this.reconnect();
                    if (typeof onclose === 'function') {
                        onclose(e);
                    }
                };
                // 用于指定连接失败后的回调函数。
                this.websocket.onerror = (e) => {
                    console.log('连接异常', e);
                    reconnect && this.reconnect();
                    if (typeof onerror === 'function') {
                        onerror(e);
                    }
                };
            } catch (e) {
                reconnect && this.reconnect();
            }
        }
    }

    // 发送消息
    send(message) {
        // readyState 1 表示已经链接并且可以通讯
        if (!this.websocket || this.websocket.readyState !== 1) {
            console.log('请确认websocket是否已经链接并且可以通讯');
            return;
        }
        this.websocket.send(JSON.stringify(message));
    }

    // 手动关闭socket
    close() {
        this.heartInterval && clearInterval(this.heartInterval);
        this.reconnectTimeout && clearTimeout(this.reconnectTimeout);
        if (!this.websocket) {
            console.log('websocket 不可用');
            return;
        }
        this.websocket.close();
    }

    // 周期性发送ping 保活
    heartCheck(timer) {
        this.heartInterval = window.setInterval(() => {
            this.send({ type: 'ping' });
        }, timer);
    }

    // 断线重连
    reconnect() {
        if (this.lockReconnect) return;
        this.lockReconnect = true;
        this.reconnectTimeout && clearTimeout(this.reconnectTimeout);
        this.reconnectTimeout = window.setTimeout(() => {
            this.socketInit(this.params);
            this.lockReconnect = false;
        }, 5000);
    }
}
export default Socket;
```