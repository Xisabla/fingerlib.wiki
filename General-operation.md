# General operation

The general way of working we have chosen is to have a monitored server we can attack which will in turn give us a JSON file we can exploit to create our dataset.

## WebGoat & Tshark

   We decided to create a server with WebGoat (a didactic tool created by the OWASP group) in order to have a server on which we can test what we need. In order to collect relevent data, we have to keep Tshark (a network protocol analyzer) running. Once the malicious request is sent to the server, we can gather the data linked to that request and use it later for our dataset creation.

## PCAP & JSON

We attack the server via Docker services and create a PCAP in which are written the malicious request data gathered by Tshark. We then use a homemade script to translate the file from PCAP to JSON. That way, we have a easier time using it to create a dataset.

## Identification

Once we have a JSON file we can read, we tag it to identify which attack type it is (a SQL injection, bruteforce, ...).