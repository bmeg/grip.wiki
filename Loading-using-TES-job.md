Load job description
```
{
    "name":        "Load Arachne",
    "description": "Load data into arachne server",
    "inputs": [
      {
        "name": "protograph",
        "url":  "swift://biostream/protograph",
        "path": "/data/protograph",
        "type": "DIRECTORY"
      }
    ],
    "outputs" : [],
    "resources" : {
      "cpu_cores": 1,
      "ram_gb":    1.0,
      "disk_gb":   100.0,
      "preemptible": false
    },
    "executors" : [
      {
        "image" : "bmeg/arachne",
        "command" : ["/load_mongograph.sh", "arachne.compbio.ohsu.edu", "bmeg-test", "/data/protograph"]
      }
    ]
}
```