
## Dependency
> Windows 11
* Python 3.12
* Keras 2.6.0 or newer
* Tensorflow 2.0.0 or Theano 0.8.0~0.9.1

## Code Structures

 - `models.py`: Neural network models for code/desc representation and similarity measure.
 
 - `main.py`: The main entry for code search, including four sub-tasks: 
     1) Train: train the code/desc representaton models; 
     2) Eval: evaluate the learnt code/desc representation models; 
     3) Code Embedding: encode code into vectors and store them to a file; 
     4) Search: search relevant code for a given query.
     
 - `configs.py`: Configurations for models defined in the `models.py`. 
   Each function defines the hyperparameters for the corresponding model.


## Usage

   ### Data Preparation
  The `/data` folder provides a small dummy dataset for quick deployment. 
  To train and test our model:
  
 
  
   ### Configuration
   
   Edit hyper-parameters and settings in `config.py`
   
   ### Train
   
   ```bash
   python main.py --mode train
   ```
   
   ### Code Embedding
   
   First, set `reload` in `config.py` to the number of optimal checkpoint, e.g., 500
   
   Then, run
   ```bash
   python main.py --mode repr_code
   ```
   
   ### Search
   
   First, set `reload` in `config.py` to the number of optimal checkpoint, e.g., 500  
   
   Then, run
   ```bash
   python main.py --mode search
   ``` 
   

## Citation
If you find it useful and would like to cite it, the following would be appropriate:
```
@inproceedings{gu2018deepcs,
  title={RESTful API Service Discovery via Comprehensive Feature Mining, Deep Neural Networks,and Contrastive Learning},
  author={Yueshen xu and Gairui Bai and WeiHao Xiao and Xinkui Zhao and Yuyu Yin and Ri Li, and Fanhao Zeng},
  booktitle={Proceedings of the 2025 23rd International Conference on Service-Oriented Computing (ICSOC 2025)},
  year={2025},
  organization={Springer}
}
```
