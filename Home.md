
## Using of library
You may use your own project or generate project using STMCubeMX
Minimum requirements is
* initialize UART is asynchronous mode
* configure DMA for RX and TX for that UART
* enable half buffer transfer interrupts for DMA (RX and TX)
* enable general interrrupts for UART
* call OneWire methods form interupts

## Code sample
```c++

  OneWire oneWire = OneWire(&huart2);
  oneWirePtr = &oneWire;
  DallasTemperature ds = DallasTemperature(&oneWire);

  uint8_t deviceCount = oneWire.getDeviceCount();
  ds.setResolution(9);
  ds.requestTemperatures();
  HAL_Delay(1000);

  for(uint8_t i=0; i<deviceCount; i++ ) {
      uint64_t  addr = oneWire.getDeviceAddress(i);
      if( ds.isTemperatureSensor(&addr)){
          float temperature = ds.getTempC(&addr);
      }
  }
```

## Wiring OneWire devices
![](https://github.com/foxhounddm/DallasTemperatureSTM32/blob/main/ow_wiring.jpg)



