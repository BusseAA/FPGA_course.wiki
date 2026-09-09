# Linux
Воспользуйтесь руководством Виктора Прутьянова ([Quartus](https://github.com/viktor-prutyanov/drec-fpga-intro/wiki/Quartus-18.1#quartus-181), [USB Blaster](https://github.com/viktor-prutyanov/drec-fpga-intro/wiki/USB-Blaster))  
# Windows
## Quartus
* Скачайте установщик Lite Edition с [сайта Intel](https://www.intel.com/content/www/us/en/products/details/fpga/development-tools/quartus-prime/resource.html).  
* Во время установки добавьте поддержку нужных устройств **Devices->Cyclone IV device support**.  
## Modelsim
* Скачайте установщик с [сайта Intel](https://www.intel.com/content/www/us/en/software-kit/750666/modelsim-intel-fpgas-standard-edition-software-version-20-1-1.html)
## USB Blaster ([источник](https://www.terasic.com.tw/wiki/Altera_USB_Blaster_Driver_Installation_Instructions))  
* После установки Quartus. 
* Подключите USB Blaster к компьютеру.  
* Перейдите в Control Panel -> Hardware and Sound -> Devices and Printers.  
* В разделе Unspecified найдите USB Blaster.  
* Right click -> Properties -> Hardware tab -> properties button  
* Нажмите Change settings.  
* Driver tab -> Update Driver.  
* Browse my computer for drivers.  
* указать требуется следующий путь \<Path to Quartus installation\>\quartus\drivers\
