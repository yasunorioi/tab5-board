# tab5-board — shared M5Stack Tab5 (ESP32-P4) display / board bring-up HAL.
#
# The pure hardware bring-up layer shared by tab5-caster and tab5-client:
# board power/I2C, the MIPI-DSI panel (ILI9881C) + ST7123 touch controller init
# tables, and the display driver. Receiver/app logic (NMEA, NTRIP, cut/fill,
# caster) lives in each app's main/, not here.
idf_component_register(
    SRCS
        "board_power.c"
        "display.c"
        "esp_lcd_st7123.c"
        "tab5_ili9881c_init.c"
        "tab5_st7123_init.c"
    INCLUDE_DIRS "."
    REQUIRES esp_lcd esp_lcd_ili9881c esp_driver_i2c esp_driver_ledc esp_mm
)
