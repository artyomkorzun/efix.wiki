# eFIX codec benchmarks

This page describes eFIX performance in message encoding/decoding of NewOrderSingle(D) message

>1=ACCOUNT|11=4|38=5000|40=2|44=400.5|54=1|55=ESH6|58=TEXT|59=0|60=20140603-11:53:03.922|167=FUT|

## Setup

To repeat these tests on your machine follow these steps:

Build JMH benchmarks
```
cd efix
gradlew jmhJar
```
Run decoding benchmark:
```
java $JVM_OPTS -jar build/libs/efix-0.0.1-jmh.jar org.efix.message.parser.MessageParserBenchmark
```

Run encoding benchmark:
```
java $JVM_OPTS -jar build/libs/efix-0.0.1-jmh.jar org.efix.message.builder.MessageBuilderBenchmark
```

## Results

The test produces the following results:

| Benchmark              |  Result (ns/op)   |  Experimental Result (ns/op) |
| ---------------------- |:-----------------:|:----------------------------:|
| decoding               |  226.397 ± 0.777  |      169.113 ± 0.056         | 
| encoding (fast)        |  239.593 ± 0.353  |      148.438 ± 0.472         | 
| encoding (checked)     |  246.071 ± 0.436  |      168.966 ± 0.106         | 

The right column represents results of experimental branch (with `-jvmArgs -Defix.disable.bounds.check=true`). 
'Fast' encoding does not not perform some of the checks (like checking buffer space on each field).

####Measured on:

* CPU: i7-5960X CPU overclocked 3.0=>4.5 GHz
* Motherboard: Asus X99-Deluxe
* OS: CentOS 7.1 
* JVM_OPTS: -Xms1G -Xmx1G -server
