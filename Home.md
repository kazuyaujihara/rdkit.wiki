Welcome to the rdkit wiki!

Build on Linux

```bash
REPO_DIR=`dirname $0`
BUILD_DIR=$REPO_DIR/build

mkdir $BUILD_DIR
pushd $BUILD_DIR
cmake .. -DPy_ENABLE_SHARED=1 \
    -DRDK_INSTALL_INTREE=ON \
    -DRDK_INSTALL_STATIC_LIBS=OFF \
    -DRDK_BUILD_CPP_TESTS=ON

make -j 16 install

cd $BUILD_DIR
export RDBASE=$BUILD_DIR
export PYTHONPATH=$BUILD_DIR:$PYTHONPATH
export LD_LIBRARY_PATH=$RDBASE/lib:/lib:/usr/local/lib:/usr/local/nvidia/lib:/usr/local/nvidia/lib64
export QT_QPA_PLATFORM='offscreen'
ctest -j 16 --output-on-failure -T Test

popd
```

