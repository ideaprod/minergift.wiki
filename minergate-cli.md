## Source 

https://github.com/claude-lecomte/minergate-cli

## Compilation

### Installation des prérequis
<pre>apt install cmake qtbase5-dev libboost-all-dev nvidia-cuda-toolkit</pre>

### Récupération des sources
<pre>git clone https://github.com/claude-lecomte/minergate-cli.git
cd minergate-cli</pre>

### Compilation
<pre>mkdir build
cmake ..
make</pre>

## Problème

### GCC6
La version actuelle de minergate-cli a été conçue pour GCC5.
Debian 9 embarque GCC6.

<pre>error: value-initialization of incomplete type 'crypto::rs_comm::<anonymous struct></pre>

D'après https://github.com/zone117x/node-cryptonote-pool/issues/175 il faut remplacer : 

<pre>return sizeof(rs_comm) + pubs_count * sizeof(rs_comm().ab[0]);</pre>
par
<pre>return sizeof(rs_comm) + pubs_count * 2 * sizeof(ec_point); /* BEWARE: Dependent on rs_comm definition above! */</pre>

### CMake 3.7
La version actuelle de minergate-cli n'est pas compatible avec CMAKE >= 3.7

<pre>nvcc fatal : Stray '"' character</pre>

https://github.com/NVIDIA/gvdb-voxels/issues/2