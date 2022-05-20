1. Prepare your project (with CMakeLists.txt in project root) or run the following command:

   `git clone https://github.com/naivesystems/analyze-demo.git && cd analyze-demo && mkdir output`

2. Prepare check_rules in an empty folder (e.g. /config/check_rules). If you are using analyze-demo, this step can be skipped. 

   example: https://github.com/naivesystems/analyze-demo/blob/master/check_rules

3. Run NaiveSystems™ Analyze Personal with Podman (suppose $PWD is your project root):

    ```bash
    podman run -v /config/:/config:Z \
    -v $PWD/:/src:O \
    -v OUTPUT:/output:Z \
    -w /src/ \
    ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515001 /opt/naivesystems/misra_analyzer \
    --show_results --project_type=cmake
    ```
   
   If you are using analyze-demo, you can directly run the following command:
   
   `podman run -v $PWD:/src:O -v $PWD/output:/output:Z ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515001 /src/run_analyzer_cmake`

   The results will also be generated in OUTPUT folder you specify or $PWD/output folder.