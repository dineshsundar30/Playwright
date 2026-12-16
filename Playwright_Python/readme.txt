For playwright installation
    for uv
    uv add pytest-playwright
    for pip
    pip install pytest-playwright


    then for all
    playwright install


to run test's
    pytest test_main.py -s -v                         --> to run file
    pytest -k "test_more_check" -s -v --headed        --> to run test with keyword

to generate a code 
playwright codegen https://rahulshettyacademy.com/loginpagePractise/

to get trace
pyest --tracing on --html=report.html      # retain-on-failure or off or on     -- view the zip file https://trace.playwright.dev/

