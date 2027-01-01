# ByteTrack

## Demo videos

### MOT17-04 sequence (ByteTrack + FRCNN detections as input)

![MOT17-04-FRCNN-bytetrack](./images/MOT17-04-FRCNN-bytetrack.gif)

### MOT17-09 sequence (ByteTrack + FRCNN detections as input)

![MOT17-09-FRCNN-bytetrack](./images/MOT17-09-FRCNN-bytetrack.gif)


## My contributions
- [ByteTrack_notes](ByteTrack_notes.md) contains notes from reading the official paper
- Reviewed implementation and [MOTCPP](https://github.com/Geekgineer/motcpp/) and tested locally on MOT17 dataset with
- Created
    - [Dockerfile](./Dockerfile) for reproducing results (albeit with CUDA drivers installed in host)
    - [devcontainer.json](./devcontainer.json) to start container instance with appropriate user, group permissions, shared volumes
    - [launch.json](./launch.json) to debug motcpp_eval executable in VSCode dev env
- Download MOT17 dataset from [here](https://www.kaggle.com/datasets/wenhoujinjust/mot-17) - it contains the official detections output for the training set as well
- Use the Dockerfile to build the docker image, and start a container instance (use Remote Dev VSCode extension)
- NOTE: The tool expects input data to be in standard MOT17 folder structure
```
dataset_root/
    seq_1/
        seqinfo.ini
        img1/
            00001.jpg
            00002.jpg
        det/
            det.txt
        gt/
            gt.txt
    seq_2/
        ....
```
- Steps to build and run the tracker (didn't use the Re-ID embedding model for now)
```bash
# goto motcpp root inside container
mkdir -p build
cmake -B build -DMOTCPP_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=install -DMOTCPP_ENABLE_ONNX=OFF -DBUILD_SHARED_LIBS=ON
cmake --build build -j$(nproc)
cmake --install build

# to run the tracker on sample dataset
export LD_LIBRARY_PATH=/workspaces/motcpp/install/lib:$LD_LIBRARY_PATH
./install/bin/motcpp_eval /mnt/data/MOT17-test/train tracker_output bytetrack
```
- If run successfully, the tracker will generate text file containing trackwise output. **When the input detections file has mismatching frames compared to input dataset, the frame_offset calculation logic in motcpp_eval comes into picture, which seems to have an issue. It seems to be taking last few frames into consideration (eg: 597 to 600, instead of 1-4, when only 4 frames are present, even if frame_ids in det.txt file says 1-4)
- motcpp_eval doesn't work (at least current implementation) with named arguments - only positional arguments work.
- [Notebook](notebooks/generate_mot17_demo_video.ipynb) can be used to generate images containing tracked bounding boxes with tracking IDs displayed on top.
- [Notebook](notebooks/bytetrack_mot17_debug.ipynb) - placeholder for functions, to debug, when things are not working as expected.

### Questions to be checked in future
- Axis aligned vs oriented bounding boxes
- Can tracking algorithm be run on GPU hardware?


## References
- [Official python implementation](https://github.com/FoundationVision/ByteTrack)
- [C++ implementation of ByteTrack that does not include an object detection algorithm](https://github.com/Vertical-Beach/ByteTrack-cpp)
