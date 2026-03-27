#
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
# Tạo môi trường tên là 'qc'
conda create -n qc -c bioconda -c conda-forge fastp fastqc -y
# Kích hoạt để sử dụng
conda activate qc
# Tạo môi trường tên là 'assembly'
conda create -n assembly -c bioconda -c ceonda-forge spades busco quast -y
# Kích hoạt
conda activate assembly
# Tạo môi trường tên là 'anno'
conda create -n anno -c bioconda -c conda-forge prokka rgi virulencefinder -y
# Kích hoạt
conda activate anno
# Kiểm tra 
spade.py --version
quast.py --version
fastp --version
prokka --version
rgi main --version
# Cài đè trực tiếp vào môi trường anno
conda install -c bioconda -c conda-forge virulencefinder -y
# Kiểm tra virulencefinder
virulencefinder.py --version


## Bioinformatics Tool Setup Guide (Conda)
## 0. Configure Conda Channels
Set up the necessary channels to ensure all packages are found:
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
# Quality Control Environment (qc)
Create Environment:
conda create -n qc -c bioconda -c conda-forge fastp fastqc -y
# Activation & Verification:
conda activate qc
fastp --version
fastqc --version
# Assembly & Evaluation Environment (assembly)
# Create Environment
conda create -n assembly -c bioconda -c conda-forge spades busco quast -y
# Activation & Verification:
conda activate assembly
spades.py --version
quast.py --version
busco --version
# Annotation & Analysis Environment (anno)
# Create Environment
conda create -n anno -c bioconda -c conda-forge prokka rgi virulencefinder -y
# Activation & Verification
prokka --version
rgi main --version
virulencefinder.py --version
# Note: If VirulenceFinder is not found, reinstall it within the environment:
conda install -c bioconda -c conda-forge virulencefinder -y