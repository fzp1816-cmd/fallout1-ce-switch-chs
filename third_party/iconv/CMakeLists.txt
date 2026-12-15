
include(FetchContent)

# Tarball instead of GIT_REPOSITORY so the build does not require a git client
# inside the devkitPro container.
FetchContent_Declare(iconv
    URL "https://github.com/sonilyan/libiconv_for_fallout2ce/archive/refs/heads/master.tar.gz"
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE
)

FetchContent_GetProperties(iconv)
if (NOT iconv_POPULATED)
    FetchContent_Populate(iconv)
endif()

add_subdirectory(${iconv_SOURCE_DIR} ${iconv_BINARY_DIR} EXCLUDE_FROM_ALL)

set(ICONV_LIBRARIES "iconv-static" PARENT_SCOPE)
set(ICONV_INCLUDE_DIRS ${iconv_SOURCE_DIR} ${iconv_BINARY_DIR}/include PARENT_SCOPE)
