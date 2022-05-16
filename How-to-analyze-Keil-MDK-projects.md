1. Prepare your project (with .uvprojx file in project) or use the following project:

   `git clone https://github.com/SeerLikeJazz/LVGL-STM32F429I-DISC1 && cd LVGL-STM32F429I-DISC1/fireware`

2. Prepare check_rules in an empty folder (e.g. /config/check_rules).

   example: https://github.com/naivesystems/analyze-demo/blob/master/check_rules

3. Run NaiveSystems™ Analyze Personal with Dokcer/Podman (suppose $PWD is your project root):
   
   Windows:
   
   ```bash
    docker run -v ${pwd}/config/:/config `
    -v ${pwd}:/src -v OUTPUT:/output `
    ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515001 `
    /opt/naivesystems/misra_analyzer `
    --show_results --project_type=keil
    ```

   Linux:

    ```bash
    podman run -v /config/:/config:Z \
    -v $PWD/:/src:O \
    -v OUTPUT:/output:Z \
    -w /src/ \
    ccr.ccs.tencentyun.com/naivesystems/analyze:2022.1.0.515001 /opt/naivesystems/misra_analyzer \
    --show_results --project_type=keil
    ```

   The results will also be generated in OUTPUT folder which you specify.