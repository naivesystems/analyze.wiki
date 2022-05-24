1. Install [Docker](https://www.docker.com/get-started/) and open it

2. Open Windows PowerShell and run the following commands:

    Get demo code:

    ```bash
    git clone https://github.com/naivesystems/analyze-demo.git
    cd analyze-demo
    mkdir output
    ```

    Run NaiveSystems™ Analyze with Docker:

    ```bash
    docker run -v ${pwd}:/src -v ${pwd}/.naivesystems:/config -v ${pwd}/output:/output ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515002 /opt/naivesystems/misra_analyzer -show_results
    ```

3. If you see this error:

    ```bash
    standard_init_linux.go:228: exec user process caused: no such file or directory
    ```

    Make sure that the text-line ending format of _run_analyzer_ is LF instead of CRLR (use Visual Studio Code or modify Git configuration settings)
