# Developer thoughts and learnings

+ In flutter, there is no provision of global persistent storage whose variables we can use in normal dart classes, hence **get_it** is used for the purpose.

+ The process of initialising the provider package and get_it package is very similar. We just need to run the setup and instantiate the class object in the void main in main.dart

+ Best way to initialise socket is this
    ```dart
    class SocketIo {
    late IO.Socket socket;
    SocketIo() {
        this.socket = IO.io(baseSocketServerUrl, <String, dynamic>{
        'transports': ['websocket'],
        'autoConnect': false,
        });
        this.socket.connect();
    }
    }
    ```

+ This was the best way I could find for scrolling to bottom for chat 
    ```dart
    Future jumpToBottom() async {
        if (_controller.hasClients)
        while (
            _controller.position.pixels != _controller.position.maxScrollExtent) {
            _controller.jumpTo(_controller.position.maxScrollExtent);
            await SchedulerBinding.instance!.endOfFrame;
        }
    }
    // here controller is the ScrollController supplied to the ListView.builder()
    ```


