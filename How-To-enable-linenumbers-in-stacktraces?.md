# Attention: As of 2.3.1-SNAPSHOT release this' isn't necessary anymore!

To enable line numbering in your stacktraces add the following option to your **robovm.xml**: 

    <useLineNumbers>true</useLineNumbers>

Please note, that linenumbers come with a **severe** runtime and **light** compile time performance penalty, because additional instructions are inserted into the final executable.