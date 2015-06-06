## ARM detection

#### First time detection
1.
    
    if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(arm|ARM)")

2.

    if((CMAKE_GENERATOR MATCHES "ARM") OR ("${arch_hint}" STREQUAL "ARM") OR (CMAKE_VS_EFFECTIVE_PLATFORMS MATCHES "ARM|arm"))

3.

    if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(arm.*|ARM.*)")


#### Usage in module configurations
1.

    if(ARM)

2.

    if(OpenCV_ARCH STREQUAL "ARM")