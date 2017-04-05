# Program Protocol

This page will describe in all detail the full program protocol to be used by the application.

## Broadcasting

The software, after having asked the user what folder he would like to share over the network will broadcast
every 30 seconds a UDP packet that follow the following BNF grammar:

    The following is VERSION 2 of the program protocol
    
    packet:     header dict
    header:     "PLUTO_" version "tport:" port
    version:    'v' number ';'
    port:       number
    dict:       'd' entry_list 'e'
    entry_list: | entry entry_list
    entry:      number ':' <number long sequence of any CHAR>
    number:     [1-9] end_number
    end_number: | [0-9]+
