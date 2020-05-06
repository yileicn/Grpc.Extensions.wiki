**说明：**  
GrpcServer.ServiceAddress:用于grpc启动后注册到服务发现的ip地址段，一般使用宿主机的ip  


**1.network使用Host**  
GrpcServer.ServiceAddress设置为192.168.\*.\*:0，表示匹配宿主机192.168开头的网卡ip, 0表示随机端口，注册到服务发现  
使用host网络  
docker run --network host mathserver -d  

**2.network使用Bridge**  
GrpcServer.ServiceAddress设置为192.168.1.15:5001,表示ip为192.168.1.15，端口为5001，注册到服务发现  
将容器的5001映射到host的5001  
docker run -p 5001:5001 mathserver -d  

**3.不注册到服务发现，使用k8s的cube-dns**  
GrpcServer.EnableDiscovery设置为false
