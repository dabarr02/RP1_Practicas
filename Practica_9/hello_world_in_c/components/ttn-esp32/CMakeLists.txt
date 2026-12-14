set(COMPONENT_SRCDIRS
    "src"
    "src/aes"
    "src/hal"
    "src/lmic"
)
set(COMPONENT_ADD_INCLUDEDIRS
    "include"
)
set(COMPONENT_REQUIRES
    nvs_flash
    mbedtls
    esp_driver_spi
    esp_driver_gpio
    esp_driver_uart
    esp_event
    esp_timer
    freertos
)

register_component()

if (IDF_VER STRGREATER_EQUAL "v4.0")
target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-expansion-to-defined)
endif()
