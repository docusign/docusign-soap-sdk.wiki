Simply add the following to your code:

```ruby
  @ds_connection.wiredump_dev = SSTDERR #or wherever you want the trace to go, object must respond to <<
```

Then, make your calls as normal. The SOAP traces will be sent to the specified location.