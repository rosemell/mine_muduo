all: client1 client2 client3 client4 client5 client6 server client tcp_srv
client1:client1.cpp
	g++ -std=c++11 $^ -o $@
client2:client2.cpp
	g++ -std=c++11 $^ -o $@
client3:client3.cpp
	g++ -std=c++11 $^ -o $@
client4:client4.cpp
	g++ -std=c++11 $^ -o $@
client5:client5.cpp
	g++ -std=c++11 $^ -o $@
client6:client6.cpp
	g++ -std=c++11 $^ -o $@

server:server.cc
	g++ -g -std=c++11 $^ -o $@
client:tcp_cli.cc
	g++ -std=c++11 $^ -o $@
tcp_srv:tcp_srv.cc
	g++ -g -std=c++11 $^ -o $@
