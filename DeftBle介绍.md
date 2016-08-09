# DeftBle的由来
   由于在写Android蓝牙低功耗程序的时候，发现蓝牙操作需要保持顺序性，但是没有搜到类似的封装，就简单封装了一下。希望能让初次使用Android BLE的同学快速入门。
# DeftBle使用
1. DeftBleManager.init(context); 程序必须在使用DeftBle前先初始化DeftBleManager
2. DeftBle deftBle = DeftBleManager.getOneDeftBle(DeftBleCallback bleCallback); 获取DeftBle操作类必须使用DeftBleManager获取。DeftBleCallback 为DeftBle的回调函数。
3. 使用DeftBle 进行ble的扫描、连接、读写操作，