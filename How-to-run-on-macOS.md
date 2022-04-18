# How to run on Windows

1. Install [Docker](https://www.docker.com/get-started/) and open it

2. Open Mac terminal and run the following commands:

    get demo code:

    ```bash
    git clone https://github.com/naivesystems/analyze-demo.git
    cd analyze-demo
    ```

    run NaiveSystems™ Analyze Personal with Docker:

    ```bash
    docker run -v $(pwd):/src -v $(pwd)/out:/output ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.0 /src/run_analyzer
    ```

3. If you are with M1 chip, please run:

    ```bash
    docker run --platform linux/amd64 -v $(pwd):/src -v $(pwd)/out:/output ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.0 /src/run_analyzer
    ```

 