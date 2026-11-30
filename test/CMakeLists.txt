find_package(Qt6 REQUIRED COMPONENTS Test)

enable_testing(true)
add_custom_target(check COMMAND ${CMAKE_CTEST_COMMAND} --output-on-failure)

include_directories("../src")

set(testFiles
    testalgorithm.cpp
    testbittorrentpeeraddress.cpp
    testbittorrenttorrentdescriptor.cpp
    testbittorrenttrackerentry.cpp
    testconceptsexplicitlyconvertibleto.cpp
    testconceptsstringable.cpp
    testdirectdownload.cpp
    testglobal.cpp
    testhttprequestparser.cpp
    testhybridcoordinator.cpp
    testhybridfilebinding.cpp
    testhybridpieceownership.cpp
    testhybridproviderhealth.cpp
    testhybridrangesource.cpp
    testhybridrangevalidation.cpp
    testhybridsidecar.cpp
    testhybridstatemachine.cpp
    testhybridtokenbucket.cpp
    testhybridurlguard.cpp
    testorderedset.cpp
    testpath.cpp
    testselfupdate.cpp
    testutilsbytearray.cpp
    testutilscompare.cpp
    testutilsdatetime.cpp
    testutilsdict.cpp
    testutilsfs.cpp
    testutilsgzip.cpp
    testutilshashvalue.cpp
    testutilsio.cpp
    testutilsmisc.cpp
    testutilsnet.cpp
    testutilsnumber.cpp
    testutilsstring.cpp
    testutilsversion.cpp
)

foreach(testFile ${testFiles})
    get_filename_component(testFilename "${testFile}" NAME_WLE)

    add_executable("${testFilename}" "${testFile}")
    target_link_libraries("${testFilename}" PRIVATE Qt::Test qbt_base)
    if (testFilename STREQUAL "testhybridcoordinator")
        # qBitFusion: this test prints nothing on stdout under CTest; write its results to a file and show them.
        add_test(NAME "${testFilename}" COMMAND "${CMAKE_COMMAND}" "-DTEST_EXE=$<TARGET_FILE:${testFilename}>"
            "-DLOG_FILE=${CMAKE_CURRENT_BINARY_DIR}/${testFilename}.log" -P "${CMAKE_CURRENT_SOURCE_DIR}/cmake/runwithlog.cmake")
    else()
        add_test(NAME "${testFilename}" COMMAND "${testFilename}")
    endif()

    add_dependencies(check "${testFilename}")
endforeach()
