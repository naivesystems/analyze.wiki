1. Prepare your project (with CMakeLists.txt in project root)

2. Prepare check_rules in an empty folder (e.g. /config/check_rules)

   example: https://github.com/naivesystems/analyze-demo/blob/master/check_rules

3. Run NaiveSystems™ Analyze Personal with Podman (suppose $PWD is your project root):

    ```bash
    podman run -v /config/:/config:Z \
    -v $PWD/:/src:O \
    -v OUTPUT:/output:Z \
    -w /src/ \
    ccr.ccs.tencentyun.com/naivesystems/analyze:2022.2.0.0(coming soon) /opt/naivesystems/misra_analyzer \
    --show_results --project_type=cmake
    ```

   The results will also be generated in OUTPUT folder which you specify.