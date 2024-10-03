## Here you can find everything for the setup of Venv(Virtual Environment), all the packages you have to install and the commands to start the training.

> [!NOTE]
> These steps are required if you clone or fork this repository.

### Step 1: Installing python 
#### Because not every version of python is compatible you need to install an older version. The [3.8.0 Version](https://www.python.org/downloads/release/python-380/) Worked.

### Step 2: Installing Venv
#### Open your explorer and find the unity project. Next open the command prompt and type in ``py -m venv venv`` it will automatically make a folder with all the data for the Virtual Environment.

### Step 3: Open the Virtual Environment and upgrade 
#### To open the Virtual Environment you have to type in: ``venv\Scripts\activate`` . if all goes well you'll see this in your command prompt:
```
(venv) c:\User\Example
```
#### Then type in: ``py -m pip install --upgrade pip`` 

### Step 4: Installing mlagents
#### This allows you to set up your agents, environments, and configurations for training. The reason for this is because the algorithms operates in two environments one is in unity(Editor side) and the other one is in Python command prompt (External training environment). 
* ####  Unity: Configures the environment and runs the simulation.
* ####  Python command prompt: Runs the ML algorithms, handles training, and saves models.

Type in: ``` pip install mlagents ```

### Step 5: Installing Torch
#### Summarize: you need to install Torch (PyTorch) when working with Unity ML-Agents because Torch is the underlying framework that ML-Agents uses to run machine learning algorithms and perform the training of neural networks. Type in: ``pip install torch torchvision torchaudio``

### Step 6: installing the right version of protobuf 
#### If you type in: ``mlagents-learn --help`` you'll probably gets a TypeError messages. The cause for this is because it didn't install the right protobuf version so you have to do it yourself.

#### Type in: ``pip install protobuf==3.20.3``

#### context: Protobuf is used to handle communication between the Unity environment and the Python training backend.The data exchanged between Unity and the Python API (e.g., observations, actions, rewards) needs to be serialized and transmitted efficiently. 

#### After the installation if you try typing:  ```mlagents-learn --help```  again and you'll see something like this it works: 

```
positional arguments:
  trainer_config_path

optional arguments:
  -h, --help            show this help message and exit
  --env ENV_PATH        Path to the Unity executable to train (default: None)
  --resume              Whether to resume training from a checkpoint. Specify a --run-id to use this option. If set, the training code loads
                        an already trained model to initialize the neural network before resuming training. This option is only valid when
                        the models exist, and have the same behavior names as the current agents in your scene. (default: False)
  --deterministic       Whether to select actions deterministically in policy. `dist.mean` for continuous action space, and `dist.argmax` for
                        deterministic action space (default: False)
  --force               Whether to force-overwrite this run-id's existing summary and model data. (Without this flag, attempting to train a
                        model with a run-id that has been used before will throw an error. (default: False)
  --run-id RUN_ID       The identifier for the training run. This identifier is used to name the subdirectories in which the trained model
                        and summary statistics are saved as well as the saved model itself. If you use TensorBoard to view the training
                        statistics, always set a unique run-id for each training run. (The statistics for all runs with the same id are
                        combined as if they were produced by a the same session.) (default: ppo)
```
#### If you still got the same issue. Then you'll have to try these two command this would help solve the problem:
- ``pip install packages``
- ``pip install numpy``

### Step 7: Running the ML

#### After all the installations you are ready to go to test the AI. To do this you'll have to type in:
``
mlagents-learn results/ppo/SR_Training_config.yaml --run-id=name
``
#### ``results/ppo/`` is the file path to the yaml file. The yaml specifies the hyperparameters used during training. ``--run`` is the command to start the training you'll have to give it a name so it will make a folder automatically with all the training data inside. 

#### If you have already named that folder you can just type in: ``--resume`` to start where it left off. Or you can just find the folder in results and delete the folder. Or just run a whole new one with a different id name. 

#### The time scale in unity will automatically change to 20 the reason for this, is so you don't have to wait to long if you give the agent a long training session. If you want to change the time scale type in: ``` mlagents-learn --time-scale=1  results/ppo/SR_Training_config.yaml --run-id=name --force```

### Extra
#### After it reached the max steps or the interval it will automaticaly make a onnx file (the brain). If it the error message:
``` Module onnx is not installed! ```
#### You have to install the onnx package. You just type in:
``` pip install onnx==1.13  ``` 
#### After that it should work. 


