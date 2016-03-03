# Quick Start #

### Open Engine ###

```java
    InetSocketAddress address = new InetSocketAddress(25000);
    SessionID sessionID = new SessionID("SENDER_ID", "TARGET_ID");

    SessionContext context = new SessionContext(address, SessionType.INITIATOR, FIXVersion.FIX44, sessionID);
    SessionProcessor processor = new SessionProcessor(context);

    SingleSessionEngine engine = new SingleSessionEngine(context, processor);
    engine.open();
```

### Close Engine ###

```java
    engine.close();
```

### Build Message ###

```java
    MutableBuffer buffer = UnsafeBuffer.allocateHeap(1024);
    MessageBuilder builder = new FastMessageBuilder();
    builder.wrap(buffer);

    builder.addByteSequence(Tag.MsgType, MsgType.ORDER_SINGLE);
    builder.addCharSequence(Tag.Account, "ACCOUNT");
    builder.addByte(Tag.OrdType, OrdType.MARKET);
    builder.addByte(Tag.Side, Side.BUY);
    builder.addCharSequence(Tag.Symbol, "ESH6");
    builder.addByte(Tag.TimeInForce, TimeInForce.DAY);
    builder.addTimestamp(Tag.TransactTime, System.currentTimeMillis());
```

### Send Message ###

```java
    engine.sendMessage(buffer, 0, builder.length());
```

### Parse Message ###
```java
    Message parser = new FastMessageParser();
    parser.wrap(buffer);

    byte side = -1;
    boolean possDup = false;
    int orderId = -1;
    ByteSequenceWrapper symbol = new ByteSequenceWrapper();

    while (parser.hasRemaining()) {
        int tag = parser.parseTag();
        switch (tag) {
            case Tag.ClOrdID:
                parser.parseInt();
                break;

            case Tag.Symbol:
                parser.parseByteSequence(symbol);
                break;

            case Tag.Side:
                side = parser.parseByte();
                break;

            case Tag.PossDupFlag:
                possDup = parser.parseBoolean();
                break;

            default:
                parser.parseValue();
        }
    }
```

### Callbacks ###
  
```java         
    SessionProcessor processor = new SessionProcessor(context) {

        protected void onStatusUpdate(SessionStatus previous, SessionStatus current) {
        }

        protected void onAdminMessage(Header header, MessageParser parser) {
        }

        protected void onAppMessage(Header header, MessageParser parser) {
        }

        protected void onError(Exception e) {
        }

    };
```