# DeftBle的由来
   由于在写Android蓝牙低功耗程序的时候，发现蓝牙操作需要保持顺序性，但是没有搜到类似的封装，就简单封装了一下。希望能让初次使用Android BLE的同学快速入门。
# DeftBle使用
1.` DeftBleManager.init(context); `程序必须在使用DeftBle前先初始化DeftBleManager<br/>
2.` DeftBle deftBle = DeftBleManager.getOneDeftBle(DeftBleCallback bleCallback);` 获取DeftBle操作类必须使用DeftBleManager获取。DeftBleCallback 为DeftBle的回调函数。<br/>
3. 使用DeftBle 进行ble的扫描、连接、读写操作，同时配合DeftBleCallback 使用。<br/>
 一个DeftBle类只能连接一个BLE设备，需要同时连接多个设备的使用`DeftBleManager.getOneDeftBle`再获取一个DeftBle 类。
 DeftBleCallback回调的参数`BluetoothGattCharacteristic、BluetoothGattDescriptor`等类不能在回调函数之外使用。
 DeftBle所有的操作都是异步的Future，使用`DeftBle.waitFuture`或者`DeftBle.waitFutureExcept`等待完成.<br/>
4. 最后每个使用`DeftBleManager.getOneDeftBle`获取的DeftBle类，必须使用`DeftBleManager.releaseOneDeftBle`释放。