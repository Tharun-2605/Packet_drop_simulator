# Packet Drop Simulator (SDN)

## Overview
Simulates packet dropping using Ryu controller and Mininet.

## Logic
- Packets from port 1 → Dropped
- Others → Forwarded
- Flow rules installed for efficiency

## Files
- packet_drop_controller.py
- topology.py

## Run
ryu-manager packet_drop_controller.py

sudo mn --custom topology.py --topo simpletopo --controller=remote

## Output
h1 → h2 : Dropped  
h2 → h3 : Works  

## Author
Tharun Ganesh S
