1. Download ShakaApktool Source

    ```
    git clone git@github.com:rover12421/ShakaApktool.git
    ```

2. Init Submodel Codes

    ```
    cd ShakaApktool
    git submodule init
    git submodule update
    ```

3. Generate Depends Codes
    ```
    gradle generateParserAntlrSource generateTreeWalkerAntlrSource generateJflexSource generateTestAntlrSource
    ```

4. Build Jar File

    ```
    gradle fatjar
    ```

5. Run Jar Test
    ```
    java -jar build/libs/ShakaApktool.jar
    ```