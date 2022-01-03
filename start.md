> docker compose up -d
```
[+] Building 42.3s (13/13) FINISHED
 => [elk_kibana internal] load build definition from Dockerfile                                                                                                                 0.0s
 => => transferring dockerfile: 227B                                                                                                                                            0.0s
 => [elk_elasticsearch internal] load build definition from Dockerfile                                                                                                          0.0s
 => => transferring dockerfile: 257B                                                                                                                                            0.0s
 => [elk_logstash internal] load build definition from Dockerfile                                                                                                               0.0s
 => => transferring dockerfile: 245B                                                                                                                                            0.0s
 => [elk_kibana internal] load .dockerignore                                                                                                                                    0.0s
 => => transferring context: 2B                                                                                                                                                 0.0s
 => [elk_elasticsearch internal] load .dockerignore                                                                                                                             0.0s
 => => transferring context: 2B                                                                                                                                                 0.0s
 => [elk_logstash internal] load .dockerignore                                                                                                                                  0.0s
 => => transferring context: 2B                                                                                                                                                 0.0s
 => [elk_kibana internal] load metadata for docker.elastic.co/kibana/kibana:7.16.2                                                                                              0.0s
 => [elk_kibana 1/1] FROM docker.elastic.co/kibana/kibana:7.16.2                                                                                                                0.2s
 => [elk_logstash internal] load metadata for docker.elastic.co/logstash/logstash:7.16.2                                                                                        6.0s
 => [elk_elasticsearch internal] load metadata for docker.elastic.co/elasticsearch/elasticsearch:7.16.2                                                                         0.0s
 => [elk_elasticsearch 1/1] FROM docker.elastic.co/elasticsearch/elasticsearch:7.16.2                                                                                           0.1s
 => [elk_logstash] exporting to image                                                                                                                                           0.0s
 => => exporting layers                                                                                                                                                         0.0s
 => => writing image sha256:571ca382c2d6eeb55d201627c8524a78c2f49e39fad29637c8029aebece2af74                                                                                    0.0s
 => => writing image sha256:aa7ae5b3a6394d9ec4a113b453da683a7fac05b56543e3e9f5db8e4e06ac9cf6                                                                                    0.0s
 => => naming to docker.io/library/elk_elasticsearch                                                                                                                            0.0s
 => => naming to docker.io/library/elk_kibana                                                                                                                                   0.0s
 => => writing image sha256:77d6102c9a6486b5d5f2c19f0848754f4cb8ae106c9b8850b7f6efd816f1bb5a                                                                                    0.0s
 => => naming to docker.io/library/elk_logstash                                                                                                                                 0.0s
 => [elk_logstash 1/1] FROM docker.elastic.co/logstash/logstash:7.16.2@sha256:571875cce736d773fb98916b98be44cc24d54357cc510558099d21ea20441008                                 36.0s
 => => resolve docker.elastic.co/logstash/logstash:7.16.2@sha256:571875cce736d773fb98916b98be44cc24d54357cc510558099d21ea20441008                                               0.0s
 => => sha256:6c8bda96bbbb937b3f6b93f2af1b41b005711e8c76cf2915b76f2ffe85ffe642 348.41MB / 348.41MB                                                                             21.0s
 => => sha256:81ec50ee8940b45abb46418e6c304cb1766f1e278faa2d6ccd8c58d9fb7abb96 2.37kB / 2.37kB                                                                                  0.0s
 => => sha256:5c8401c9eb71c92ee9955ec8fd7b69062d2704b3f148fcbe0ad9f15909a9acba 10.05kB / 10.05kB                                                                                0.0s
 => => sha256:5f728a8d42f6a51298aafcfe7ae6de227bb92aeb939123002eed6ae05d28a72c 117.95MB / 117.95MB                                                                              8.3s
 => => sha256:0a9931bafa228954c568dc95fc7437d71986ef150f2d52f03ef4077d92ff6975 7.17MB / 7.17MB                                                                                  3.9s
 => => sha256:571875cce736d773fb98916b98be44cc24d54357cc510558099d21ea20441008 743B / 743B                                                                                      0.0s
 => => sha256:3e0b8069ebc1dc24656906b366f8a37f7e15b0d5cd72fc4563eb18558fbc076d 2.03kB / 2.03kB                                                                                  5.0s
 => => sha256:a8851a66a6f679944577a60789108ee79df3ac7de771f6e6afc566f70afe4925 393.22MB / 393.22MB                                                                             24.2s
 => => sha256:510f92c0d593d44b185a2f23f0e0c27accacc2e1d6c04115c028a4079f4dc113 398B / 398B                                                                                      9.9s
 => => extracting sha256:5f728a8d42f6a51298aafcfe7ae6de227bb92aeb939123002eed6ae05d28a72c                                                                                       4.3s
 => => sha256:1cb2e4fc65767b0a3d3fae017bb115d2372426517c1a73c8db18bb148b67a045 295B / 295B                                                                                     11.1s
 => => sha256:ddfac9e13cc576853a16eb006b06a042e6097d6f6491c6504491a8143b032731 497B / 497B                                                                                     13.3s
 => => extracting sha256:0a9931bafa228954c568dc95fc7437d71986ef150f2d52f03ef4077d92ff6975                                                                                       0.2s
 => => sha256:fac13faf0ed87dd0f4d5e99b76cfc74af3554f5c63228f108daf4b5014c45aea 331B / 331B                                                                                     14.4s
 => => sha256:db697f84da92a4bb66ebde20e20397f88cb74196666e998730e329144035fd7a 2.96kB / 2.96kB                                                                                 15.4s
 => => sha256:3642f16f5160c0fcea6dbbd6b654399e07b758fa72f1389ddf886ec2bb2685d1 513B / 513B                                                                                     16.4s
 => => sha256:efc684a6da645dda04596fc00423866402cd6850dfbcfc82990856940fd350da 1.63MB / 1.63MB                                                                                 18.8s
 => => extracting sha256:6c8bda96bbbb937b3f6b93f2af1b41b005711e8c76cf2915b76f2ffe85ffe642                                                                                       7.1s
 => => extracting sha256:3e0b8069ebc1dc24656906b366f8a37f7e15b0d5cd72fc4563eb18558fbc076d                                                                                       0.1s
 => => extracting sha256:a8851a66a6f679944577a60789108ee79df3ac7de771f6e6afc566f70afe4925                                                                                       5.6s
 => => extracting sha256:510f92c0d593d44b185a2f23f0e0c27accacc2e1d6c04115c028a4079f4dc113                                                                                       0.0s
 => => extracting sha256:1cb2e4fc65767b0a3d3fae017bb115d2372426517c1a73c8db18bb148b67a045                                                                                       0.0s
 => => extracting sha256:ddfac9e13cc576853a16eb006b06a042e6097d6f6491c6504491a8143b032731                                                                                       0.0s
 => => extracting sha256:fac13faf0ed87dd0f4d5e99b76cfc74af3554f5c63228f108daf4b5014c45aea                                                                                       0.0s
 => => extracting sha256:db697f84da92a4bb66ebde20e20397f88cb74196666e998730e329144035fd7a                                                                                       0.0s
 => => extracting sha256:3642f16f5160c0fcea6dbbd6b654399e07b758fa72f1389ddf886ec2bb2685d1                                                                                       0.0s
 => => extracting sha256:efc684a6da645dda04596fc00423866402cd6850dfbcfc82990856940fd350da                                                                                       0.1s

Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them
[+] Running 5/5
 ⠿ Network elk_elk                Created                                                                                                                                       0.1s
 ⠿ Volume "elk_elasticsearch"     Created                                                                                                                                       0.0s
 ⠿ Container elk-elasticsearch-1  Started                                                                                                                                       0.8s
 ⠿ Container elk-logstash-1       Started                                                                                                                                       1.6s
 ⠿ Container elk-kibana-1         Started                                                                                                                                       1.6s
```

> http://localhost:5601/
```
elastic
changeme
```