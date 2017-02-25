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
Run encoding benchmark
```
java -jar  build/libs/efix-0.0.1-jmh.jar org.efix.message.parser.MessageParserBenchmark
```

Run decoding benchmark
```
java -jar  build/libs/efix-0.0.1-jmh.jar org.efix.message.builder.MessageBuilderBenchmark
```

## Results

The following results were measured on i7-5960X CPU overclocked 3.0=>4.4 GHz running on Asus X99-Deluxe motherboard:


| Benchmark              |    Result        |
| ---------------------- |:----------------:|
| MessageParserBenchmark |  237.014 ± 0.723 |
| MessageBuilderBenchmark | 244 ns/op |
