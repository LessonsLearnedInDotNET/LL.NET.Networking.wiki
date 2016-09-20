# The Meat of the Library

The [TCP Base Client](https://github.com/LessonsLearnedInDotNET/LL.NET.Networking/blob/master/CommonLib/TCP_Base_Client.cs) is the central class of this entire project.

# How it Works

Our base client is built off of the TcpClient from the System.Net.Sockets library. The general idea is that we connect to an endpoint (a server) and then send and receive formatted messages. All these processes are designed to run asynchronously, using the .NET **_begin_** method prefix, for maximum efficiency.

## Connecting

### TCP Client

### TCP Server Client

## Sending

When we send messages to our endpoint we first "pack them up". This means that we add 4 bytes to the front of the message to specify how long the message is. This ends up helping on the receiving end. For example: if we send two messages:
```csharp
byte[] message1 = new byte[] { 0xB1, 0x6B, 0x01 };
byte[] message2 = new byte[] { 0xBE, 0xEF }:
```
and the endpoint receives them at the same time, we'll end up with `B16B01BEEF` as a single message, _unless_ we know where to split the messages apart. So using our previous example, our base class modifies our messages so they end up looking more like this:
```csharp
byte[] modifiedMessage1 = new byte[] { 0x00, 0x00, 0x00, 0x03, 0xB1, 0x6B, 0x01 };
byte[] modifiedMessage2 = new byte[] { 0x00, 0x00, 0x00, 0x02, 0xBE, 0xEF };
```
where the first 4 bytes say our message size. So when we receive a message we can look at the first 4 bytes and know how much data belongs to a particular transmission.

Because the send method only accepts byte arrays as inputs, the following conversions are provided for reference.

### Converting a string to a byte array

```csharp
string stringToSend = "Look ma! No hands!";
byte[] arrayToSend = System.Text.Encoding.ASCII.GetBytes(stringToSend);
```

### Serializing a class to a byte array

Sending a class is a little bit trickier. Note that if you are sending multiple different types of classes you're going to need to include something in the message to distinguish one class from another. So for this example, let's assume that we have reserved a byte `classCode` to specify the message type, which will allow us to send up to 255 different messages.

```csharp
public static byte[] SerializeAClass(object classToSerialize, byte classCode)
{
  // Create serializer and stream
  XmlSerializer serializer = new XmlSerializer(classToSerialize.GetType());
  MemoryStream dataStream = new MemoryStream();

  // Serialize the data
  serializer.Serialize(dataStream, classToSerialize);

  // Get the byte array from the data
  byte[] serializedObj = dataStream.ToArray();

  // Add a spot to our array for the class code
  byte[] finalArray = new byte[1 + serializedObj.Length];
  Buffer.BlockCopy(serializedObj, 0, finalArray, 1, serializedObj.Length);

  // Set class type
  finalArray[0] = classCode;

  return finalArray;
}
```

## Receiving

Once connected, we listen for messages from our endpoint in a continuous loop that breaks under 2 conditions
* We shutdown the client
* We've lost connection to the endpoint
  * Something went wrong when we sent data
  * Something went wrong when we were receiving data

When we receive a message it will be packed up neatly in a [TCP_Message](https://github.com/LessonsLearnedInDotNET/LL.NET.Networking/blob/master/CommonLib/TCP_Message.cs) class and trigger a `MessageReceived` event.

### Extracting a string from a byte array

```csharp
// The following is an example handler for our TCP Client's "MessageRecieved" event
private void WeJustGotAMessage(object sender, TCP_Message e)
{
  byte[] theUglyRawMessage = e.Message;
  int theLengthOfTheMessage = e.Length;
  string theSecretMessageInsideTheArray = System.Text.Encoding.ASCII.GetString(
    theUglyRawMessage,
    0,
    theLengthOfTheMessage);
}
```

### De-serializing a class from a byte array