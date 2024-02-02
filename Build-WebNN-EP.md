WebNN EP is built base on [ONNX Runtime for Web](https://onnxruntime.ai/docs/build/web.html#build-onnx-runtime-for-web).

## Prerequisites

Following https://onnxruntime.ai/docs/build/web.html#prerequisites to install all prerequisites.

## Build
WebNN EP depends on JSEP, in order to take the advantage of its `jsepWrapAsync` and `runAsync` implementation in [`js_internal_api.js`](https://github.com/microsoft/onnxruntime/blob/main/onnxruntime/wasm/js_internal_api.js) for enabling the WebNN async API usage in WebNN EP.

1. Use the following command line to build wasm with SIMD support:
- Build Release:
> C:\code\onnxruntime>.\build.bat --config Release --build_wasm --enable_wasm_simd --use_jsep --use_webnn --target onnxruntime_webassembly --enable_wasm_api_exception_catching --disable_rtti --skip_tests
- Build Debug (optional for debug purpose):
> C:\code\onnxruntime>.\build.bat --config Debug --build_wasm --enable_wasm_simd --use_jsep --use_webnn --target onnxruntime_webassembly --enable_wasm_debug_info --skip_tests  

Or you can build wasm with SIMD + multi-thread support:
- Build Release:
> C:\code\onnxruntime>`.\build.bat --config Release --build_wasm --enable_wasm_simd --enable_wasm_threads --use_jsep --use_webnn --target onnxruntime_webassembly --enable_wasm_api_exception_catching --disable_rtti --skip_tests`
- Build Debug (optional for debug purpose):
> C:\code\onnxruntime>.\build.bat --config Debug --build_wasm --enable_wasm_simd --enable_wasm_threads --use_jsep --use_webnn --target onnxruntime_webassembly --enable_wasm_debug_info --skip_tests

2. Prepare `js/web`:
>C:\code\onnxruntime>`cd js`  
C:\code\onnxruntime\js>`npm ci`  
C:\code\onnxruntime\js>`cd common`  
C:\code\onnxruntime\js\common>`npm ci`  
C:\code\onnxruntime\js\common>`cd ..\web`  
C:\code\onnxruntime\js\web>`npm ci`  
C:\code\onnxruntime\js\web>`npm run pull:wasm`  

If you build with SIMD support:
- For Release:
>C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd.js .\lib\wasm\binding\ort-wasm-simd.jsep.js`  
C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd.wasm .\dist\ort-wasm-simd.jsep.wasm`  
- For Debug:
>C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Debug\ort-wasm-simd.js .\lib\wasm\binding\ort-wasm-simd.jsep.js`  
C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Debug\ort-wasm-simd.wasm .\dist\ort-wasm-simd.jsep.wasm`

If you build with SIMD + multi-thread support:
- For Release:
>C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd-threaded.js .\lib\wasm\binding\ort-wasm-simd-threaded.jsep.js`  
C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Release\ort-wasm-simd-threaded.wasm .\dist\ort-wasm-simd-threaded.jsep.wasm`  
- For Debug:
>C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Debug\ort-wasm-simd-threaded.js .\lib\wasm\binding\ort-wasm-simd-threaded.jsep.js`  
C:\code\onnxruntime\js\web>`copy /Y ..\..\build\Windows\Debug\ort-wasm-simd-threaded.wasm .\dist\ort-wasm-simd-threaded.jsep.wasm`  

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
```js
       if (webnn) {
         chromiumFlags.push('--enable-experimental-web-platform-features');
+        chromiumFlags.push('--enable-features=WebMachineLearningNeuralNetwork');
       }

```
>C:\code\onnxruntime\js\web>`npm ci`  
>C:\code\onnxruntime\js\web>`npm run build`  
>C:\code\onnxruntime\js\web>`npm test -- model <path-to-ort-model-test-folder> -b=webnn --wasm-number-threads=1 --debug`  
>e.g. `npm run test -- suite1 -b=webnn --wasm-number-threads 1 --debug --webnn-device-type gpu`

## Usage
Make sure the files mentioned above are put in dist folder.

- Consume from <script> tag:

```js
<script src="./dist/ort.all.min.js"></script>
```  
or  
```js
<script src="./dist/ort.all.js"></script>
```

- Consume from package:

```js
import {Env, Tensor, InferenceSession} from "onnxruntime-web/experimental";
```

- Use released version:

WebNN EP has been released in onnxruntime-web dev channel started from [1.18.0-dev.20240126](https://www.npmjs.com/package/onnxruntime-web/v/1.18.0-dev.20240126-fc44f96ad5), you can either use this version or a newer one.
```js
<script src="https://cdnjs.cloudflare.com/ajax/libs/onnxruntime-web/1.18.0-dev.20240126-fc44f96ad5/ort.all.min.js" integrity="sha512-YZnoZqAi/xvZBkTDkyLGRAcNST4wpq/vtIJ+0NCvC8j0qJ9WyVWNfqSLe6co1VOoKfX+zc415jLZaCQuVu/QqA==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```
or
```
npm i onnxruntime-web@1.18.0-dev.20240126-fc44f96ad5
```

- Set ORT Web ENV:
```js
ort.env.wasm.numThreads = 4; // only available when build Wasm with SIMD + multi-threads, and the server allows SharedArrayBuffer
ort.env.wasm.simd = true; // must set to true as we only build Wasm with SIMD
ort.env.wasm.proxy = false; // true for running behind Worker, WebNN doesn't support as its async API is not exposed in Worker
ort.env.logLevel = 'warning'; // set the severity level for logging. 'verbose' | 'info' | 'warning' | 'error' | 'fatal'
ort.env.debug = false;  // true for build Wasm with Debug
```

- Create ORT inference session:

```js
const options = {
  executionProviders: [
    {
      name: 'webnn',
      deviceType: 'cpu', // 'cpu' or 'gpu'
      powerPreference: "default",
      numThreads: 1, // allows using multi-threads for for WebNN deviceType 'cpu'
    },
  ],
}
// Free dimension override. Only need for the model with dynamic input shape.
options.freeDimensionOverrides = {
  batch_size: 1, // "batch_size", a example of dynamic dimension name in the input shape
};
options.logSeverityLevel = 0; // 0: kVERBOSE|1: kINFO|2: kWARNING|3: kERROR|4: kFATAL
// Check https://github.com/microsoft/onnxruntime/blob/main/js/common/lib/inference-session.ts#L47 for more options.

// Create inference session.
const session = await ort.InferenceSession.create(modelPath, options);
```

- Run ORT inference session:
```js
// prepare inputs
const dataA = new Float32Array(12).fill(1);
const dataB = new Float32Array(12).fill(2);
const tensorA = new ort.Tensor('float32', dataA, [3, 4]);
const tensorB = new ort.Tensor('float32', dataB, [4, 3]);

// prepare feeds. use model input names as keys.
const feeds = {
  a: new Tensor('float32', dataA, [3, 4]),
  b: new Tensor('float32', dataB, [4, 3])
};

// feed inputs and run
const results = await session.run(feeds);
```

Check more examples of API usage from https://github.com/microsoft/onnxruntime-inference-examples/tree/main/js.