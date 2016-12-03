Welcome to the rgbdslam_freiburg wiki!
I have this problem to compile:
//////////////////
~/catkin_ws/src/rgbdslam# cmake .
-- Using CATKIN_DEVEL_PREFIX: /home/benaissa/catkin_ws/src/rgbdslam/devel
-- Using CMAKE_PREFIX_PATH: /home/benaissa/catkin_ws/devel;/opt/ros/hydro
-- This workspace overlays: /home/benaissa/catkin_ws/devel;/opt/ros/hydro
-- Using PYTHON_EXECUTABLE: /usr/bin/python
-- Python version: 2.7
-- Using Debian Python package layout
-- Using CATKIN_ENABLE_TESTING: ON
-- Call enable_testing()
-- Using CATKIN_TEST_RESULTS_DIR: /home/benaissa/catkin_ws/src/rgbdslam/test_results
-- Found gtest sources under '/usr/src/gtest': gtests will be built
-- catkin 0.5.90
-- Using these message generators: gencpp;geneus;genlisp;genpy
-- Eigen found (include: /usr/include/eigen3)
-- checking for module 'openni-dev'
--   package 'openni-dev' not found
-- checking for module 'openni-dev'
--   package 'openni-dev' not found
-- checking for module 'openni-dev'
--   package 'openni-dev' not found
-- looking for PCL_COMMON
-- looking for PCL_KDTREE
-- looking for PCL_OCTREE
-- looking for PCL_SEARCH
-- looking for PCL_IO
-- looking for PCL_SAMPLE_CONSENSUS
-- looking for PCL_FILTERS
-- looking for PCL_GEOMETRY
-- looking for PCL_VISUALIZATION
-- looking for PCL_OUTOFCORE
-- looking for PCL_FEATURES
-- looking for PCL_SEGMENTATION
-- looking for PCL_PEOPLE
-- looking for PCL_REGISTRATION
-- looking for PCL_RECOGNITION
-- looking for PCL_KEYPOINTS
-- looking for PCL_SURFACE
-- looking for PCL_TRACKING
-- looking for PCL_APPS

------------------------------------------------------------------

Compiling SiftGPU...
mkdir -p ../../../build/siftgpu
mkdir -p ./bin 
ln ../data/ -d -s -f
g++ -o ../../../build/siftgpu/GLTexImage.o ../src/SiftGPU/GLTexImage.cpp -g -O2 -I../include -fPIC -L/usr/lib64 -L/usr/lib -L./bin -Wall -Wno-deprecated -pthread   -march=native -mfpmath=sse -c 
/tmp/cchKMnlp.s: Assembler messages:
/tmp/cchKMnlp.s:395: Error: no such instruction: `vfmadd312ss 24(%esp),%xmm1,%xmm0'
/tmp/cchKMnlp.s:437: Error: no such instruction: `vfmadd312ss 40(%esp),%xmm1,%xmm0'
/tmp/cchKMnlp.s:465: Error: no such instruction: `vfmadd312ss 36(%esp),%xmm1,%xmm0'
make: *** [../../../build/siftgpu/GLTexImage.o] Erreur 1

------------------------------------------------------------------

CMake Error at CMakeLists.txt:162 (MESSAGE):
  SiftGPU cannot be compiled.  Returned: 2

-- Configuring incomplete, errors occurred!
//////////////////////////////
 Do you have idea about a SiftGPU cannot be compiled.  Returned: 2
