The InferenceServerMgmt application allows users to manage, configure, start and stop inference servers.It provides the following capabilities:
* Download models (supports .gguf files)
* Download inference server (currently supports llama.cpp)
* Downloads can be paused and continued, even after a factory restart
* Create inference server configuration (e.g. which model to use, port, context window size)
* Start/Stop configured inference servers with a previously defined configuration

With the InferenceServerMgmt application installed, a new entry is added to the Factory Manager (Inference Server Mgmt). There, all capabilities are accessible. A history is kept that provides information on what actions were taken. Exceptions are reported with an id that can be cross-referenced with the entries in the request history.

The application defines two XynaProperties:
* xint.inference.inference_server_basepath
* xint.inference.model_path
They define the paths where inference servers and models are downloaded to and read from, respectively.

Two storables are included. They use the HISTORY connection type and are stored in the following tables:
* inferenceserverconfiguration
* inferenceservermanagementrequesthistory


You can find download links for llama.cpp here https://github.com/ggml-org/llama.cpp/releases

https://github.com/ggml-org/llama.cpp/releases/download/b{{VERSION}}/llama-b{{VERSION}}-bin-ubuntu-x64.tar.gz


Models (.gguf) can for instance be found on https://huggingface.co.