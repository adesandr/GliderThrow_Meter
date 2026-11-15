idf_component_register(SRCS "esp_mad_task_vBattery.c"
                    INCLUDE_DIRS "" "${PROJECT_DIR}/../Includes" "${IDF_PATH}/components/esp_adc/include"
                    PRIV_REQUIRES esp_driver_gpio
                    REQUIRES esp_adc)
