# Add the PN532 driver and optional bus-recovery helper to your STM32CubeMX2 CMake target.
# Set PN532_HAL2_ENABLE_BUS_RECOVERY=0 in pn532_hal2.h/project definitions if you do not
# want to include i2c_bus_recovery.c.

target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    pn532/pn532_hal2.c
    pn532/i2c_bus_recovery.c
)

target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/pn532
)
