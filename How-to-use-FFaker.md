There being no wiki or instruction for noobs - of which I am myself one - I will endeavour to educate, as best as I can, on how to use this gem. Please correct me or improve on the following if you see fit to do so.

**Who is your gem and what does it do?**

Ok. You need some test data. Let's say you are creating a model called Client. Each client has a name and an address. Normally you would create your own test data using factory girl. But there is no need for that. You can simply create clients - using FFaker to specify a particular client name, or address or phone number etc etc. It will randomly create a client name and a client address for you based on the data stored  in the gem.

When you run the test you might get a client: "Donald" from "1600 PA avenue" or you could get "Salman bin Abdulaziz Al Saud" who has a getaway home in "Kensington". FFaker can create it for you. 

**Example of FFaker in use**

So basically it will give me a random name, and a random product model, and put it into a Project model under the respective attribute. I have not tested this code, but it will give you a rough idea of how to actually use Ffaker.

```ruby
FactoryGirl.define do
  factory :project do
    name { FFaker::Name.name }
    no { FFaker::Product.model }
    client_id "1"
  end
end
```

Please review the documentation on the categories you have at your disposal. There are many. you can mix and match.

good luck and i hope this helps you.



