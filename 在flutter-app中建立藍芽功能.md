為了使用能同時支援Android和IOS系統的藍芽，我選擇了flutter_blue這個library。
[導入library]

將flutter_blue相關資源放入要執行專案的lib中，其中包含 flutter_blue.dart, src 和 gen資料夾。
在pubspec.yaml中的dependencies裡面加入flutter_blue : ^0.8.0 (使用版本)
在lib/main.dart裡面import 'package:[專案名]/flutter_blue.dart'

初始化flutter_blue物件 : FlutterBlue flutterBlue = FlutterBlue.instance


[使用藍牙功能]

判斷藍芽狀態 : 開啟狀況 flutterBlue.state.listen(state)，開啟 : state=BluetoothState.on, 關閉 : state=BluetoothState.on
掃描裝置 : flutterBlue.scan().listen(scanResult)，用device=scanResult.device得到裝置資訊，分別可以得到device.name, device.id, scanResult.rssi
連接設備 : 設定在十秒內(可調整)連接，否則視為失敗 await device.connect(autoConnect:false, timeout:Duration(seconds:10))
讀取裝置資料 : mNotifyCharacteristic.value.listen(value)

***更多藍牙使用方法可以參考 : Flutter：手把手教你进行BLE应用的开发-flutter_blue