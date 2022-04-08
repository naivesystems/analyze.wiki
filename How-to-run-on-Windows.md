# How to run on Windows

1. Install [Docker](https://www.docker.com/get-started/) and open it with administrator privileges from Run

2. Open Windows PowerShell with administrator privileges from Run and run the following commands:

    get demo code:

    ```bash
    git clone https://github.com/naivesystems/analyze-demo.git
    cd analyze-demo
    ```

    run NaiveSystems™ Analyze Personal with Docker:

    ```bash
    docker run -v ${pwd}:/src -v ${pwd}/out:/output ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.0 /src/run_analyzer
    ```

3. If you encountered with such error:

    ```bash
    standard_init_linux.go:228: exec user process caused: no such file or directory
    ```

    Make sure that the text-line ending format of _run_analyzer_ is LF instead of CRLR (use Visual Studio Code or modify Git configuration settings)
