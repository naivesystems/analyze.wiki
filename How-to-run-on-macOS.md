1. Install [Docker](https://www.docker.com/get-started/) and open it

2. Open Mac terminal and run the following commands:

    Get demo code:

    ```bash
    git clone https://github.com/naivesystems/analyze-demo.git
    cd analyze-demo
    mkdir output
    ```

    Run NaiveSystems™ Analyze with Docker:

    ```bash
    docker run -v $(pwd):/src -v $(pwd)/.naivesystems:/config -v $(pwd)/output:/output ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515002 /opt/naivesystems/misra_analyzer -show_results
    ```

3. If you are with M1 chip, please run:

    ```bash
    docker run --platform linux/amd64 -v $(pwd):/src -v $(pwd)/.naivesystems:/config -v $(pwd)/output:/output ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515002 /opt/naivesystems/misra_analyzer -show_results
    ```

 