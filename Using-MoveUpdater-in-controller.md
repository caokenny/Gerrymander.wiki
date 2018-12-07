## MoveUpdate Class:
![](https://user-images.githubusercontent.com/31998828/49627400-a56ee700-f9ac-11e8-90c8-43af7b67b86e.png)
## MoveUpdater Class:
![](https://user-images.githubusercontent.com/31998828/49627417-bd466b00-f9ac-11e8-86d1-f0923f604f49.png)

In your algorithm, you should make a list of MoveUpdate that will be used to keep track of all moves made.
![](https://user-images.githubusercontent.com/31998828/49627775-abfe5e00-f9ae-11e8-907f-c6e0b0173fda.png)

Every-time you execute a move, it needs to be passed to client side to update the map. Make a MoveUpdate Object to keep track of that move that you just made and add it to the list of MoveUpdate Objects you made.
![](https://user-images.githubusercontent.com/31998828/49627732-722d5780-f9ae-11e8-800e-895317ff348d.png)

When algorithm is done with 10 iterations or whatever condition you have it on, make a new MoveUpdater Object and call setUpdates() to the list of MoveUpdates you have. Return that MoveUpdater.
![](https://user-images.githubusercontent.com/31998828/49627657-0945df80-f9ae-11e8-8b45-4685bd92ed24.png)

On your controller side, you call your algorithm to do 10 iterations and it should return that MoveUpdater you just return before. Now you can just return that MoveUpdater Object you got and it will automatically be parsed to JSON to client side for reading.
![](https://user-images.githubusercontent.com/31998828/49627484-157d6d00-f9ad-11e8-8560-b19aebc940ef.png)
