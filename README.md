SDN Controller Project: L2 Learning Switch with Ryu and Mininet
Overview
This project implements a custom Software-Defined Networking (SDN) controller using the Ryu framework, tested on a virtual network built with Mininet. The controller separates the network's control logic (decision-making) from the underlying switches (data forwarding), which is the foundational principle of SDN.
The controller implements Layer 2 (MAC-based) learning switch behavior: it dynamically learns which hosts are connected to which switch ports by observing traffic, then uses this knowledge to forward packets directly to their destination instead of flooding the entire network.
This project was built as part of ongoing research interest in Software-Defined Networking, 5G/6G communications, and intelligent network automation, in preparation for a Final Year Project on SDN in 5G Radio Access Networks.
---
Technologies Used
Component	Technology
Operating System	Ubuntu 24.04 (via WSL2 on Windows)
Network Emulator	Mininet
SDN Controller Framework	Ryu (v4.34)
Programming Language	Python 3.8 (in an isolated virtual environment)
Protocol	OpenFlow 1.3
Switch	Open vSwitch (OVS)
---
Network Topology
The custom topology (`topo.py`) consists of:
2 OpenFlow switches: `s1`, `s2`
4 hosts: `h1`, `h2` (connected to `s1`), `h3`, `h4` (connected to `s2`)
1 link connecting `s1` and `s2`
```
    h1        h3
     \        /
      s1 --- s2
     /        \
    h2        h4
```
```python
from mininet.topo import Topo

class MyTopo(Topo):
    def build(self):
        s1 = self.addSwitch('s1')
        s2 = self.addSwitch('s2')

        h1 = self.addHost('h1')
        h2 = self.addHost('h2')
        h3 = self.addHost('h3')
        h4 = self.addHost('h4')

        self.addLink(h1, s1)
        self.addLink(h2, s1)
        self.addLink(h3, s2)
        self.addLink(h4, s2)

        self.addLink(s1, s2)

topos = {'mytopo': (lambda: MyTopo())}
```
---
Controller Design
The controller (`controller.py`) is a Ryu application (`LoadBalancerSwitch`) that:
Installs a default flow rule on each switch when it connects, telling it to forward any unmatched packet to the controller for a decision (`switch_features_handler`).
Learns MAC-to-port mappings for every switch, per-switch — each time a packet arrives, it records which port the source MAC address came in on (`packet_in_handler`).
Makes forwarding decisions:
If the destination MAC has already been learned, the packet is sent directly out the correct port.
If not, the packet is flooded to all ports (standard learning-switch behavior for unknown destinations).
Installs flow rules proactively for known destinations, so future packets between the same hosts are forwarded directly by the switch hardware/software — without needing to consult the controller again. This significantly improves performance after the first packet.
Logs every forwarding decision it makes, printing the switch ID, source MAC, destination MAC, and input port for transparency and debugging.
Full Controller Code
```python
from ryu.base import app_manager
from ryu.controller import ofp_event
from ryu.controller.handler import CONFIG_DISPATCHER, MAIN_DISPATCHER
from ryu.controller.handler import set_ev_cls
from ryu.ofproto import ofproto_v1_3
from ryu.lib.packet import packet, ethernet

class LoadBalancerSwitch(app_manager.RyuApp):
    OFP_VERSIONS = [ofproto_v1_3.OFP_VERSION]

    def __init__(self, *args, **kwargs):
        super(LoadBalancerSwitch, self).__init__(*args, **kwargs)
        self.mac_to_port = {}

    @set_ev_cls(ofp_event.EventOFPSwitchFeatures, CONFIG_DISPATCHER)
    def switch_features_handler(self, ev):
        datapath = ev.msg.datapath
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser
        match = parser.OFPMatch()
        actions = [parser.OFPActionOutput(ofproto.OFPP_CONTROLLER, ofproto.OFPCML_NO_BUFFER)]
        self.add_flow(datapath, 0, match, actions)

    def add_flow(self, datapath, priority, match, actions):
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser
        inst = [parser.OFPInstructionActions(ofproto.OFPIT_APPLY_ACTIONS, actions)]
        mod = parser.OFPFlowMod(datapath=datapath, priority=priority, match=match, instructions=inst)
        datapath.send_msg(mod)

    @set_ev_cls(ofp_event.EventOFPPacketIn, MAIN_DISPATCHER)
    def packet_in_handler(self, ev):
        msg = ev.msg
        datapath = msg.datapath
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser
        in_port = msg.match['in_port']

        pkt = packet.Packet(msg.data)
        eth = pkt.get_protocols(ethernet.ethernet)[0]
        dst = eth.dst
        src = eth.src
        dpid = datapath.id

        self.mac_to_port.setdefault(dpid, {})
        self.mac_to_port[dpid][src] = in_port

        print("packet in switch=%s src=%s dst=%s in_port=%s" % (dpid, src, dst, in_port))

        if dst in self.mac_to_port[dpid]:
            out_port = self.mac_to_port[dpid][dst]
        else:
            out_port = ofproto.OFPP_FLOOD

        actions = [parser.OFPActionOutput(out_port)]

        if out_port != ofproto.OFPP_FLOOD:
            match = parser.OFPMatch(in_port=in_port, eth_dst=dst)
            self.add_flow(datapath, 1, match, actions)

        data = None
        if msg.buffer_id == ofproto.OFP_NO_BUFFER:
            data = msg.data

        out = parser.OFPPacketOut(datapath=datapath, buffer_id=msg.buffer_id,
                                   in_port=in_port, actions=actions, data=data)
        datapath.send_msg(out)
```
---
Setup & Installation
The project runs on Ubuntu (via WSL2 on Windows) with an isolated Python 3.8 virtual environment (Ryu requires an older Python/setuptools/eventlet stack incompatible with modern defaults).
```bash
# Install WSL2 + Ubuntu (Windows only)
wsl --install

# Inside Ubuntu:
sudo apt update && sudo apt upgrade -y
sudo apt install mininet -y
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install python3.8 python3.8-venv python3.8-distutils -y

# Create isolated environment for Ryu
python3.8 -m venv ~/sdn-env38
source ~/sdn-env38/bin/activate
pip install "setuptools==57.5.0" wheel
pip install ryu --no-build-isolation
pip install "eventlet==0.30.2"
```
---
Running the Project
Terminal 1 — Start the controller:
```bash
source ~/sdn-env38/bin/activate
cd ~/sdn-project
ryu-manager controller.py
```
Terminal 2 — Start the Mininet topology:
```bash
cd ~/sdn-project
sudo mn --custom topo.py --topo mytopo --controller remote,ip=127.0.0.1,port=6633
```
At the `mininet>` prompt, test connectivity:
```bash
pingall
```
---
Results
Full Network Connectivity Test
Running `pingall` across all 4 hosts confirmed complete, error-free connectivity:
```
h1 -> h2 h3 h4
h2 -> h1 h3 h4
h3 -> h1 h2 h4
h4 -> h1 h2 h3
*** Results: 0% dropped (12/12 received)
```
Every host successfully reached every other host — both within the same switch and across switches — with zero packet loss.
Latency Test
A direct ping between `h1` and `h3` (on different switches) measured:
```
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max/mdev = 0.132/0.441/1.059 ms
```
Controller Activity Log
The controller's live output confirms it is actively processing and forwarding traffic across both switches:
```
packet in switch=1 src=3e:3a:54:7c:3c:0f dst=33:33:00:00:00:02 in_port=2
packet in switch=1 src=aa:07:94:0d:9c:68 dst=33:33:00:00:00:02 in_port=1
packet in switch=2 src=32:18:ef:a5:f0:eb dst=33:33:00:00:00:02 in_port=2
packet in switch=2 src=3e:ad:fc:80:8a:1d dst=33:33:00:00:00:02 in_port=3
```
Each line shows the controller correctly identifying the switch, learning source MAC addresses, and recording input ports — the core mechanism behind its forwarding decisions.
---
Future Work
During development, an extended version of this project was attempted with two parallel links between `s1` and `s2`, intended to demonstrate dynamic load balancing across redundant paths — directly relevant to the Software-Defined Networking and traffic engineering research this project is meant to support.
This introduced a Layer 2 network loop, requiring Spanning Tree Protocol (STP) to safely disable one redundant link and prevent broadcast storms. While STP was successfully enabled on the switches, achieving reliable, fully-converged connectivity in this specific virtualized (WSL2 + OVS) environment proved to be a significant environment-specific engineering challenge within the project's time constraints.
Planned future extensions:
Implement proper redundant-path topology with verified STP convergence
Add dynamic, congestion-aware load balancing across multiple paths using real-time port statistics (OpenFlow `OFPPortStatsRequest`)
Benchmark throughput and latency improvements using `iperf` under simulated congestion
Extend the topology to model a simplified 5G RAN scenario aligned with ongoing Final Year Project work on SDN in 5G Radio Access Networks
---
Author
Hina Usman
Electrical Engineering Undergraduate, COMSATS University Islamabad
Research interests: SDN, 5G/6G Communications, AI-Driven Networking, Network Automation
