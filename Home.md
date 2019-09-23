Welcome to the KnetMiner wiki!

This wiki contains detailed information about the installation and development of KnetMiner, and how to set up a knowledge network using an Ondex produced knowledge-network graph.

### Brief overview

KnetMiner effectively enables the visualisation and interaction of integrated biological data within an easy-to use, user-friendly, web-page environment. 

It utilises an [Ondex-knet-builder](https://github.com/Rothamsted/ondex-knet-builder/wiki) derived knowledge-network, in an _OXL_ format. Using KnetMiner, users can enter their search terms into the web pages search engine. The KnetMiner client will then send the search-terms to the KnetMiner Java server, which searches the _OXL_ for any concepts/nodes relating to the search terms. The search results are then aggregated and scored using a Lucene search. The server then sends the results back to the client, after which the client parses and represents them visually to the user. A snapshot of KnetMiners Network View is shown below:



