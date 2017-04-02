### CyclicBarrier<br>
並行処理を行っている各スレッドの足並みをそろえる
* トリップ（各スレッドの足並みが揃い、バリアを通過する）
***

### CopyOnWriteArrayList<br>
* リストの操作（addとか）の際にConcurrentModificationExceptionをスローしない<br>
* 変更操作が行われるときにリストのコピーに変更操作を行う->配列のサイズが大きいとオーバーヘッドが大きくなるため、<br>
CopyOnWriteArrayListは適さない
