set( CMAKE_INCLUDE_CURRENT_DIR_IN_INTERFACE ON )

add_library( ${LIB_NAME} 
		Parser.hpp
		Parser.cpp
		ProductData.hpp
		ProductData.cpp)

target_link_libraries(${LIB_NAME} PUBLIC nlohmann_json::nlohmann_json)
# AGWA: XMLParser is linked, and the BSDF XML functions compiled, only with OPTICS_PARSER_XML.
# The definition is PUBLIC so Parser.hpp declares the functions only where they exist.
if(OPTICS_PARSER_XML)
	target_link_libraries(${LIB_NAME} PUBLIC xmlParser)
	target_compile_definitions(${LIB_NAME} PUBLIC OPTICS_PARSER_XML)
endif()

if(NOT "${fPIC}")
  set(fPIC ON)
endif()

if(fPIC)
  set_property(TARGET ${LIB_NAME} PROPERTY POSITION_INDEPENDENT_CODE ON)
endif()


if (CMAKE_COMPILER_IS_GNUCC)
    target_compile_options(${LIB_NAME} PRIVATE -Wall -Wextra -pedantic -Werror) 
endif()
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_compile_options(${LIB_NAME} PRIVATE -Wall -Wextra -pedantic -Werror )
endif()
if (MSVC)
    target_compile_options(${LIB_NAME} PRIVATE /W4 /WX)
endif()


target_compile_features(${LIB_NAME} PRIVATE cxx_std_17)
