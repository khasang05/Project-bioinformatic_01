#
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
# Tạo môi trường tên là 'qc'
conda create -n QC fastp fastqc -y
# Kiểm tra 
conda activate QC
fastp --version
fastqc --version
# Tạo môi trường tên là 'assembly'
conda create -n Assembly spades busco quast -y
# Kiểm tra 
conda activate Assembly
spades.py --version
busco --version
quast.py --version
# RGI
conda create -n env_rgi rgi -y
# Kiểm tra 
conda activate env_rgi
rgi main --version
# Prokka 
conda create -n env_prokka prokka -y
# Kiểm tra 
conda activate env_prokka
prokka --
# Virulencefinder 
conda create -n env_virulence virulencefinder -y
# Kiểm tra 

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

# Project s.aureus
# Tạo và di chuyển vào thư mục 
mkdir project_s.aureus
cd project_s.aureus
# Tạo thư mục script, data, result 
mkdir script
mkdir data
mkdir result
# Di chuyển vào thư mục scirpt
cd script
# Tạo file trong scirpt 
touch down.sh fastp.sh fastqc.sh assembly.sh busco.sh quast.sh prokka.sh rgi.sh virulence.sh
# Di chuyển sang thư mục data
cd ../data
# Upload data đã tải vào thư mục data
