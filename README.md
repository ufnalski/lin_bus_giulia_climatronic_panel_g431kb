# Alfa Romeo Giulia climatronic panel (STM32G431KB)
An exercise inspired by [Alfa Romeo Giulia elektroWentylator BUS LIN & CAN](https://www.youtube.com/watch?v=198Pw5S7pik) (eCarEdu). The part number is [01561461520](https://allegro.pl/listing?string=01561461520). A brute-force hack from my side - no prior info on IDs of LIN-bus frames.

![Alfa Romeo Giulia climatronic panel in action](/Assets/Images/alfa_giulia_climatronic_panel_in_action.jpg)
![Alfa Romeo Giulia climatronic panel experiment setup](/Assets/Images/alfa_giulia_climatronic_panel_setup.jpg)
![Alfa Romeo Giulia climatronic panel PCB](/Assets/Images/alfa_giulia_climatronic_panel_pcb.jpg)
![Alfa Romeo Giulia climatronic panel pinout](/Assets/Images/alfa_giulia_climatronic_panel_pinout.jpg)
![Alfa Romeo Giulia climatronic panel frames](/Assets/Images/alfa_giulia_climatronic_panel_frames.JPG)

# Missing files?
Don't worry :slightly_smiling_face: Just log in to MyST and hit Alt-K to generate /Drivers/CMCIS/ and /Drivers/STM32G4xx_HAL_Driver/ based on the .ioc file. After a couple of seconds your project will be ready for building.

# What's inside?
* [MLX80051 LIN transceiver](https://www.mouser.com/datasheet/2/734/MLX80050_51_30_31_Datasheet_Melexis-953282.pdf) (Melexis)
* [TLC5941 16 channel LED driver with dot correction and grayscale PWM control (x2)](https://www.ti.com/product/TLC5941) (Texas Instruments)
* [R5F109LBJ 16-bit microcontroller](https://www.digikey.co.uk/en/products/detail/renesas-electronics-corporation/R5F109LBCJFB-10/19235729) (Renesas)

# Call for action
Create your own [home laboratory/workshop/garage](http://ufnalski.edu.pl/control_engineering_for_hobbyists/2025_dzien_otwarty_we/Dzien_Otwarty_WE_2025_Control_Engineering_for_Hobbyists.pdf)! Get inspired by [ControllersTech](https://www.youtube.com/@ControllersTech), [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop), [Andreas Spiess](https://www.youtube.com/@AndreasSpiess), [GreatScott!](https://www.youtube.com/@greatscottlab), [bitluni's lab](https://www.youtube.com/@bitluni), [ElectroBOOM](https://www.youtube.com/@ElectroBOOM), [Phil's Lab](https://www.youtube.com/@PhilsLab), [atomic14](https://www.youtube.com/@atomic14), [That Project](https://www.youtube.com/@ThatProject), [Paul McWhorter](https://www.youtube.com/@paulmcwhorter), [Max Imagination](https://www.youtube.com/@MaxImagination), [Nikodem Bartnik](https://www.youtube.com/@nikodembartnik), and many other professional hobbyists sharing their awesome projects and tutorials! Shout-out/kudos to all of them!

> [!WARNING]
> Human-machine interfaces - do try them at home :exclamation:

200+ challenges to start from: [Control Engineering for Hobbyists at the Warsaw University of Technology](http://ufnalski.edu.pl/control_engineering_for_hobbyists/Control_Engineering_for_Hobbyists_list_of_challenges.pdf).

Stay tuned :sunglasses:
