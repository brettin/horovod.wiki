Welcome to my notes on running the CANDLE benchmarks in data parallel mode using the Uber horovod technology.

Currently, these codes are in the https://github.com/brettin/horovod repository, in the examples directory.

**1. Testing the installation with a simple debug script**

`pushd examples  ` 
`qsub debug.sh   `

If horovod is correctly installed and you environment is in good shape, you should get output like this:

`/global/homes/b/brettin/horovod_install_prasanna   `  
`local_rank=0, rank=0, size=2   `
`local_rank=0, rank=1, size=2   `


**2. To run the keras_mnist.py example on cori.nersc.gov,** 

`sbatch qsub_cori.sh`

**3. To run the nt3 benchmark on cori**

`git clone https://github.com/ECP-Candle/Benchmarks`   
`git checkout data_parallel`   
`pushd Benchmarks/Pilot1/NT3/`   

a) Set the number of nodes to run on in `nt3_baseline_keras2_qsub_cori.sh`   
b) Change the number of epochs if you want to in `nt3_default_model.txt`. The number of epochs can be reduced by the number of the nodes. So if in single node mode you want 400 epochs, and you do 200 nodes, then set the epochs to 2. 

qsub nt3_baseline_keras2_qsub_cori.sh   
calls   
nt3_baseline_keras2_cori.sh   

