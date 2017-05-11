**Who does this gem do?**

Ok. You need some test data. 

Let's say you are creating a model:

* Client with attributes:
   * name
   * address

You'd have to think up a name and address. That can get pretty tedious. 

Let Ffaker create those names for you, based on the data stored  in the gem.

When you run the test you might get a client: "Donald" from "1600 PA avenue" or a different name depending on what the gem selected. 

**Example of FFaker in use**

So basically it will give me a random name, and a random product model, and put it into a Project model under the respective attribute. I have not tested this code, but it will give you a rough idea of how to actually use Ffaker.

```ruby
FactoryGirl.define do
  factory :project do
    name { FFaker::Name.name }
    no { FFaker::Product.model }
  end
end
```

good luck and i hope this helps you.



