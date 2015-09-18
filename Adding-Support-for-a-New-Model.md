### Add the Client Model

Under the `DdrAux::Client` namespace, create a new subclass of `DdrAux::Client::Model`.

- Required: Set the `path`, which is the *relative URL path* to add to the root API URL of the ddr-aux web service.
- Optional: If the ddr-aux source model has Rails "timestamps" and you want the serialized time values automatically coerced back into `Time` instances, add `coerce_timestamps!` the model definition.  By default, the model will coerce the conventional timestamp fields `created_at` and `updated_at`; however, you can provide a (splatted) list of symbols for the fields to coerce.

```ruby
module DdrAux::Client
  class License < Model
    # Ex. DdrAux::Client.api_url = "http://localhost:3000/api"
    # Base path for License methods => "http://localhost:3000/api/licenses"
    self.path = "/licenses"

    # Coerce :created_at and :updated_at fields to Time instances 
    coerce_timestamps!
  end
end
```

### Autoloading the Model

Add an `autoload` statement to `lib/ddr_aux/client.rb`

```ruby
module DdrAux
  module Client
    # ...
    autoload :License, "ddr_aux/client/license"
  end
end
```

### Adding Convenience Methods to the Client API

Don't do this -- I'm think seriously about deprecating and removing `DdrAux::Client::Api`.