<pre>
Assets
 ├─UnitySensors
 │  ├─Documentation
 │  ├─Editor
 │  │  ├─Attributes
 │  │  └─Utils
 │  │      └─ScanPattern
 │  ├─Runtime
 │  │  ├─Materials
 │  │  │  ├─SimpleMaterials
 │  │  │  └─Velodyne
 │  │  ├─Models
 │  │  ├─Prefabs
 │  │  │  ├─Camera
 │  │  │  │  ├─DepthCamera
 │  │  │  │  ├─RGBCamera
 │  │  │  │  └─RGBDCamera
 │  │  │  ├─GPS
 │  │  │  ├─IMU
 │  │  │  ├─LiDAR
 │  │  │  │  ├─Livox
 │  │  │  │  └─Velodyne
 │  │  │  └─Sample
 │  │  ├─RawData
 │  │  │  └─LivoxScanPattern
 │  │  ├─ScriptableObjects
 │  │  │  └─ScanPatterns
 │  │  │      ├─Livox
 │  │  │      └─Velodyne
 │  │  ├─Scripts
 │  │  │  ├─Attributes
 │  │  │  ├─Sensors
 │  │  │  │  ├─Camera
 │  │  │  │  │  ├─DepthCamera
 │  │  │  │  │  ├─RGBCamera
 │  │  │  │  │  └─RGBDCamera
 │  │  │  │  ├─GPS
 │  │  │  │  ├─GroundTruth
 │  │  │  │  ├─IMU
 │  │  │  │  ├─LiDAR
 │  │  │  │  │  ├─Livox
 │  │  │  │  │  └─Velodyne
 │  │  │  │  └─TF
 │  │  │  ├─Utils
 │  │  │  │  ├─AttachableScriptableObject
 │  │  │  │  ├─DepthCamera
 │  │  │  │  ├─GeoCoordinates
 │  │  │  │  ├─Noise
 │  │  │  │  └─ScanPattern
 │  │  │  │      ├─CSVLiDARScanPattern
 │  │  │  │      └─RotatingLiDARScanPattern
 │  │  │  └─Visualizers
 │  │  │      ├─Camera
 │  │  │      │  ├─DepthCamera
 │  │  │      │  ├─RGBCamera
 │  │  │      │  └─RGBDCamera
 │  │  │      ├─GPS
 │  │  │      ├─IMU
 │  │  │      └─LiDAR
 │  │  │          ├─Livox
 │  │  │          ├─PointsMesh
 │  │  │          ├─ScanPattern
 │  │  │          └─Velodyne
 │  │  └─Shaders
 │  ├─Samples
 │  │  ├─Camera
 │  │  │  ├─DepthCamera
 │  │  │  ├─RGBCamera
 │  │  │  └─RGBDCamera
 │  │  ├─GPS
 │  │  ├─IMU
 │  │  ├─LiDAR
 │  │  │  ├─Livox
 │  │  │  └─Velodyne
 │  │  └─TF
 │  └─Tests
 └─UnitySensorsROS
     ├─Documentation
     ├─Editor
     ├─Runtime
     │  ├─Prefabs
     │  │  ├─Camera
     │  │  │  └─RGBCamera
     │  │  ├─IMU
     │  │  └─LiDAR
     │  │      ├─Livox
     │  │      └─Velodyne
     │  ├─ScriptableObjects
     │  │  └─NMEAFormats
     │  └─Scripts
     │      ├─Messages
     │      │  ├─Nmea
     │      │  │  └─msg
     │      │  └─Velodyne
     │      │      └─msg
     │      ├─Publishers
     │      │  ├─Camera
     │      │  │  ├─DepthCamera
     │      │  │  ├─RGBCamera
     │      │  │  └─RGBDCamera
     │      │  ├─GPS
     │      │  ├─GroundTruth
     │      │  ├─IMU
     │      │  ├─LiDAR
     │      │  │  ├─Livox
     │      │  │  └─Velodyne
     │      │  └─TF
     │      ├─Serializers
     │      │  ├─Camera
     │      │  ├─GPS
     │      │  │  └─NMEA
     │      │  │      └─Formats
     │      │  ├─GroundTruth
     │      │  ├─IMU
     │      │  ├─LiDAR
     │      │  │  ├─Livox
     │      │  │  ├─PointCloud2
     │      │  │  └─Velodyne
     │      │  └─TF
     │      └─Utils
     │          └─Clock
     ├─Samples
     │  ├─Camera
     │  │  ├─DepthCamera
     │  │  ├─RGBCamera
     │  │  └─RGBDCamera
     │  ├─GPS
     │  ├─IMU
     │  └─LiDAR
     │      ├─Livox
     │      └─Velodyne
     └─Tests
</pre>