# How To 

## Instantiate a Client

### Client Properties

* tda.token.refresh (Required) - the refresh token for TDA OAuth. See [Simple Auth for Local Apps](https://developer.tdameritrade.com/content/simple-auth-local-apps) to create it.
* tda.client_id (Required) - Your TDA Client ID which is created when you register your app with TDA. See [Getting Started](https://developer.tdameritrade.com/content/getting-started). 
* tda.url (Optional) - URL root of the API which defaults to [https://apis.tdameritrade.com/v1](https://apis.tdameritrade.com/v1).
* tda.debug.bytes.length (Optional) - How many bytes does the logging interceptor debug to output? -1 is unlimited and is the default. 

### Using a Properties File and Default Constructor
Drop a file named in the root of your classpath named _tda-api.properties_. With a default Maven project, the location is _src/main/resources_. Then instantiate a client using the default constructor:
```java
TdaClient client = new HttpTdaClient();`
```

### Setting the Properties in Constructor:
```java
Properties props = new Properties();
props.set("tda.client_id", "...");
props.set("tda.token.refresh", "...")

TdaClient tdaClient = new HttpTdaClient(props);
```

## Fetch Market Quotes:
The TDA api allows fetching quotes for equities, mutual funds, futures, options, etc. The _TdaClient_ always returns one or more [Quote](http://td-ameritrade-client.studerw.com.s3-website-us-east-1.amazonaws.com/com/studerw/tda/model/quote/Quote.html) objects which can then be cast to the actual class based on the underlying [AssetType](http://td-ameritrade-client.studerw.com.s3-website-us-east-1.amazonaws.com/com/studerw/tda/model/AssetType.html). For example:

```java
List<String> symbols = Arrays.asList("VTSAX", "MSFT", "NOK/JPY", "$SPX.X", "MSFT_061821P65", "SPY");
final List<Quote> quotes = client.fetchQuotes(stocks);

assertThat(quotes.get(0)).isInstanceOf(MutualFundQuote.class);
assertThat(quotes.get(1)).isInstanceOf(EquityQuote.class);
assertThat(quotes.get(2)).isInstanceOf(ForexQuote.class);
assertThat(quotes.get(3)).isInstanceOf(IndexQuote.class);
assertThat(quotes.get(4)).isInstanceOf(OptionQuote.class);
assertThat(quotes.get(5)).isInstanceOf(EtfQuote.class);
```