1. Prepare your project (with CMakeLists.txt)

2. Prepare check_rules in CONFIG_PATH

    example: https://github.com/naivesystems/analyze-demo/blob/master/check_rules

3. Run NaiveSystems™ Analyze Personal with Podman:

    ```bash
    podman run -v {CONFIG_PATH}:/config:Z \
    -v $PWD/:/src:O \
    -v $PWD/out:/output:Z \
    -w /src/ \
    ccr.ccs.tencentyun.com/naivesystems/analyze:2022.2.0.0(coming soon) /opt/naivesystems/misra_analyzer \
    --show_results --project_type=cmake
    ```