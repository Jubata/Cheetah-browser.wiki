### Release build                                                                                                                               
target_os = "android"                                                                                                                                                                          
target_cpu = "arm"  # (default)                                                                                                                                                                
is_debug = false                                                                                                                                                                               
is_component_build = false                                                                                                                                                                     
is_clang = true                                                                                                                                                                               
symbol_level = 1                                                                                                                                                                               
proprietary_codecs = true                                                                                                                                                                      
ffmpeg_branding = "Chrome"                                                                                                                                                                     
is_java_debug = false                                                                                                                                                                          
is_official_build = true        
use_jumbo_build = true

### X64 Build
target_os = "linux"                                                                                                                                                                            
target_cpu = "x64" # (default)                                                                                                                                                                 
is_debug = false                                                                                                                                                                               
is_component_build = false                                                                                                                                                                     
is_clang = true                                                                                                                                                                                
symbol_level = 1                                                                                                                                                                               
is_official_build = true   
use_jumbo_build = true

### Debug
target_os = "android"                                                                                                                                                                          
target_cpu = "arm"  # (default)                                                                                                                                                                
is_debug = true                                                                                                                                                                                
is_component_build = false                                                                                                                                                                     
is_clang = false                                                                                                                                                                               
symbol_level = 1                                                                                                                                                                               
is_java_debug = true                                                                                                                                                                           
is_official_build = false                                                                                                                           