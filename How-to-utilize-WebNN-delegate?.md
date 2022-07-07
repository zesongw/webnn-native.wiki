In TFLite, you can use either of the following two options to speed up inference:

1. Utilize the [external delegate](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate) mechanism.
2. Utilize the [model runner](https://github.com/huningxin/tflite-support/tree/webnn_delegate_0.2.0) mechanism.
## Option 1: Leverage external delegate
### Install the OpenVINO toolkit  
Please follow this guide to [Install OpenVINO™ Runtime](https://docs.openvino.ai/latest/openvino_docs_install_guides_install_runtime.html) and configure the environment. **Be sure to install the 2021.4.2 LTS runtime version, as other versions may not be compatible.**
On Windows, if you choose to use [permanent solution](https://www.intel.com/content/www/us/en/support/articles/000033440/software/development-software.html)
you need to append the [WebNN libs path](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate/cc_lib/win32_x64) to the Path variable.
### Verify the WebNN Delegate is working
To verify that the WebNN delegate is working correctly, run the integration tests for the [webnn-tflite-delegate package](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate) found in the root directory of the repository. To run the integration tests, run these commands in the package's directory:
```bash
# In webnn-tflite-delegate/
npx yarn
npx yarn test-integration
```
You should see an output like this:
```bash
WebNN delegate: WebNN device set to 0.
INFO: Created TensorFlow Lite WebNN delegate for device Default and power Default.

============================
Hi there 👋. Looks like you are running TensorFlow.js in Node.js. To speed things up dramatically, install our node backend, which binds to TensorFlow C++, by running npm i @tensorflow/tfjs-node, or npm i @tensorflow/tfjs-node-gpu if you have CUDA. Then call require('@tensorflow/tfjs-node'); (-gpu suffix for CUDA) at the start of your program. Visit https://github.com/tensorflow/tfjs-node for more details.
============================
label: wine bottle
score:  0.934505045413971
.


1 spec, 0 failures
Finished in 0.446 seconds
Randomized with seed 58441 (jasmine --random=true --seed=58441)
Done in 8.07s.
```
If the OpenVINO toolkit environment is not set correctly, you may see an output like this:
```powershell
# On Windows
error Command failed with exit code 3221225477.
```
or 
```shell
# On Linux
SIGSEGV (exit code 139)
```
make sure you configure the environment variables of your shell as described in the installation instructions for [Linux](https://docs.openvino.ai/latest/openvino_docs_install_guides_installing_openvino_linux.html#step-3-configure-the-environment) or [Windows](https://docs.openvino.ai/latest/openvino_docs_install_guides_installing_openvino_windows.html#step-2-configure-the-environment) ( [permanent solution](https://www.intel.com/content/www/us/en/support/articles/000033440/software/development-software.html)), or by running the setupvars.sh (Linux) or setupvars.bat (Windows) command located in the [webnn-tflite-delegate](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate) directory.
### Installing 
you can install the webnn-tflite-delegate package with 
```bash
npm i --save webnn-tflite-delegate
```
### Usage
import the delegate
```javascript
const {WebNNDelegate, WebNNDevice} = require('webnn-tflite-delegate');
```
Register the WebNN delegate while loading a TFLite model in tfjs-tflite-node by adding it to the list of delegates in the TFLite options:
```javascript
const model = await loadTFLiteModel(modelPath, {
  delegates: [new WebNNDelegate({webnnDevice: WebNNDevice.CPU})],
});
```
