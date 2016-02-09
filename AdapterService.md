WSDL's file URI https://quiet-gorge-90409.herokuapp.com/ws/adapter?wsdl

### SOAP Services:

**getSong()**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <getSong xmlns="http://ws.adapter.introsde/"/>
    </Body>
</Envelope>
```

Response

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:getSongResponse xmlns:ns2="http://ws.adapter.introsde/">
            <return>https://soundcloud.com/steven-wilson/luminol</return>
            <return>Luminol</return>
        </ns2:getSongResponse>
    </S:Body>
</S:Envelope>
```


**getQuote()**


Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <getQuote xmlns="http://ws.adapter.introsde/"/>
    </Body>
</Envelope>
```


Response

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:getQuoteResponse xmlns:ns2="http://ws.adapter.introsde/">
            <return>Perfection is boring. Getting better is where all the fun is.
</return>
            <return>Dragos Roua</return>
        </ns2:getQuoteResponse>
    </S:Body>
</S:Envelope>
```