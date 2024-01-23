WebNN EP is built base on [ONNX Runtime for Web](https://onnxruntime.ai/docs/build/web.html#build-onnx-runtime-for-web).

## Prerequisites

Following https://onnxruntime.ai/docs/build/web.html#prerequisites to install all prerequisites.

## Build
WebNN EP depends on JSEP, in order to take the advantage of its `jsepWrapAsync` and `runAsync` implementation in [`js_internal_api.js`](https://github.com/microsoft/onnxruntime/blob/main/onnxruntime/wasm/js_internal_api.js) for enabling the WebNN async API usage in WebNN EP.

1. Use the following command line to build wasm with SIMD support:
> C:\code\onnxruntime>`.\build.bat --config Release --build_wasm --enable_wasm_simd --use_jsep --use_webnn --target onnxruntime_webassembly --enable_wasm_api_exception_catching --disable_rtti --skip_tests`

Or you can build wasm with SIMD + multi-thread support:
> C:\code\onnxruntime>`.\build.bat --config Release --build_wasm --enable_wasm_simd --enable_wasm_threads --use_jsep --use_webnn --target onnxruntime_webassembly --enable_wasm_api_exception_catching --disable_rtti --skip_tests`


2. Prepare `js/web`:
>C:\code\onnxruntime>`cd js`  
C:\code\onnxruntime\js>`npm ci`  
C:\code\onnxruntime\js>`cd common`  
C:\code\onnxruntime\js\common>`npm ci`  
C:\code\onnxruntime\js\common>`cd ..\web`  
C:\code\onnxruntime\js\web>`npm ci`  
C:\code\onnxruntime\js\web>`npm run pull:wasm`  

If you build with SIMD support:
>C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd.js .\lib\wasm\binding\ort-wasm-simd.jsep.js`  
C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd.wasm .\dist\ort-wasm-simd.jsep.wasm`  

If you build with SIMD + multi-thread support:
>C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd-threaded.js .\lib\wasm\binding\ort-wasm-simd-threaded.jsep.js`  
C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd-threaded.wasm .\dist\ort-wasm-simd-threaded.jsep.wasm`  

3. Build Web artifacts: 
>C:\code\onnxruntime\js\web>`npm run build`

This generates the final JavaScript bundle files to use. They are under folder `<ORT_ROOT>/js/web/dist`.

## Run npm tests

- Run with Chrome Stable (Support WebNN CPU deviceType only at present):  
> C:\code\onnxruntime\js\web>`npm test -- model <path-to-ort-model-test-folder> -b=webnn --wasm-number-threads=1 --debug`

- Run with Chrome Canary (Support both WebNN CPU and GPU deviceType):  
set `CHROME_BIN` ENV:  
> C:\code\onnxruntime\js\web>`set CHROME_BIN=<path-to-chrome-canary>`  

WebNN GPU backend requires additional Chromium flag `WebMachineLearningNeuralNetwork`, add it to `js/web/script/test-runner-cli.ts`:
```
       if (webnn) {
         chromiumFlags.push('--enable-experimental-web-platform-features');
+        chromiumFlags.push('--enable-features=WebMachineLearningNeuralNetwork');
       }

```
>C:\code\onnxruntime\js\web>`npm ci`  
>C:\code\onnxruntime\js\web>`npm run build`  
>C:\code\onnxruntime\js\web>`npm test -- model <path-to-ort-model-test-folder> -b=webnn --wasm-number-threads=1 --debug`  
>e.g. `npm run test -- suite1 -b=webnn --wasm-number-threads 1 --debug --webnn-device-type gpu`

## How to consume
Make sure the files mentioned above are put in dist folder.

- Consume from <script> tag:

```<script src="./dist/ort.all.min.js"></script>```  
or  
```<script src="./dist/ort.all.js"></script>```


- Consume from package:

```import {Tensor, InferenceSession} from "onnxruntime-web/experimental";```