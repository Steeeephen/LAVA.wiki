# GPU Support

As of 2.0.2, LAVA now uses DNNs for text recognition on the timer. As a result, the program no longer runs quite as efficiently on low-powered machines with CPUs. To run the model on a GPU, follow [this setup guide](https://www.pyimagesearch.com/2020/02/03/how-to-use-opencvs-dnn-module-with-nvidia-gpus-cuda-and-cudnn/) or a similar guide for other GPU manufacturers in order to run OpenCV's DNN module with GPU support. As I run LAVA on a CPU machine, I can't specify the difference in speed or fix any bugs that pop up. It's an experimental feature but looks promising
