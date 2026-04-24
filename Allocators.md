This procject provide two allocator classes:
- [PSRAMAllocatorH264](https://pschatzmann.github.io/codec-h264-ESP32S3/classesp__h264_1_1PSRAMAllocatorH264.html)
- [RAMAllocatorH264](https://pschatzmann.github.io/codec-h264-ESP32S3/classesp__h264_1_1RAMAllocatorH264.html)

The default allcoator is defined in [H264Config.h](https://github.com/pschatzmann/codec-h264-ESP32S3/blob/main/src/H264Config.h).

Alterntively you can indicate the allocator as template paramter:

```C++
H264Encoder<PSRAMAllocatorH264<uint8_t>> encoder;
H264Decoder<PSRAMAllocatorH264<uint8_t>> decoder;
```
