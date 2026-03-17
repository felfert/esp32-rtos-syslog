idf_component_register(
    SRCS syslog.c
    PRIV_REQUIRES esp_timer log esp_netif
    INCLUDE_DIRS .
)

target_compile_definitions(${COMPONENT_LIB} PRIVATE "-D__EVENTGROUP=${CONFIG_EVENTGROUP_NAME}")
target_compile_definitions(${COMPONENT_LIB} PRIVATE "-D__NTP_SYNCED=${CONFIG_NTP_SYNCED}")
target_compile_definitions(${COMPONENT_LIB} PRIVATE "-D__WIFI_CONNECTED=${CONFIG_WIFI_CONNECTED}")
target_compile_definitions(${COMPONENT_LIB} PRIVATE "-D__MSG_QUEUED_VALUE=${CONFIG_MSG_QUEUED_VALUE}")
