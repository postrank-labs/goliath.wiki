Goliath could be restarted seamlessly using shared socket manager [Einhorn](https://github.com/stripe/einhorn) without dropping any requests.

## How it works?

Your should run goliath using `einhorn -n WORKERS -b 127.0.0.1:3000 ruby app.rb --einhorn` command.

Then Einhorn will open socket on master process and spawn goliath processes which will receive socket's file descriptor number using environment variable. Goliath should be spawned with `--einhorn` options which tell them attach server to already opened socket. 

Einhorn should wait for an explicit acknowledgement from the process, by default, Einhorn will use a timer ack of 1 second. That means that if your process hasn't exited after 1 second, it is considered ACK'd and healthy. You can modify this timeout to be more appropriate for your application (and even set to 0 if desired). Just pass a -m FLOAT. 

Also your can use `-m manual` option if you want to send manual ack from your process when it's ready for serving requests. Manual ack example

```ruby
require 'einhorn/worker'
Einhorn::Worker.ack!
```

