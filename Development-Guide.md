# Create environment
## For Windows
TBA

## For macOS
### Requirements
- Homebrew
- Anaconda or Miniconda

### Install deps.
```bash
brew install libass zimg automake pkg-config libtool
```

### Create conda env.
```bash
conda env create -f conda_env.yml
source activate uma-dev
```

### Install FFMS2
```bash
source activate uma-dev
git clone https://github.com/FFMS/ffms2.git
cd ./ffms2
git checkout 2.23

export PKG_CONFIG_PATH=$CONDA_PREFIX/lib/pkgconfig
./configure --prefix=$CONDA_PREFIX
make
make install
```

### Install VapourSynth
```bash
source activate uma-dev

git clone https://github.com/vapoursynth/vapoursynth.git
cd ./vapoursynth

git checkout R44
export PKG_CONFIG_PATH=$CONDA_PREFIX/lib/pkgconfig
./autogen.sh
./configure --prefix=$CONDA_PREFIX
make
make install

pip install VapourSynth==44
```

### Initialize Git-Submodules
After cloning UMATracker repos., initialize Git-Submodules.
```bash
git submodule init
git submodule update
```

# Run
```
python main.py
```

# Debugging
## For browser debugging
Run `python main.py` after setting `QTWEBENGINE_REMOTE_DEBUGGING`, then access `http://localhost:8080/`.
```bash
export QTWEBENGINE_REMOTE_DEBUGGING=8080
```