Add gem to gemfile:

```gem 'actionpack-action_caching'```

Add this to the Products controller of choice:

```cache_sweeper :product_observer, only: [:create, :update, :show]```
```caches_action :index , cache_path: :products_path```

Add observer:

```
class ProductObserver < ActionController::Caching::Sweeper
  observe Product

  def after_commit(product)
    expire_cache(product)
  end

  def after_destroy(product)
    expire_cache(product)
  end

  private

  def expire_cache(product)
    ActionController::Base.new.expire_fragment('/products/index.json')
  end
end
```

application.rb

```
config.active_record.observers = :product_observer
config.autoload_paths << "#{config.root}/app/observers"
```

specs

```

require 'rails_helper'

RSpec.describe ProductObserver do
  let(:cache) { Rails.cache }

  describe "after_commit" do
    it "should expire the cache when after_commit is called" do
      instance_double = instance_double(ActionController::Base)

      allow(ActionController::Base).to receive(:new).and_return(instance_double)
      allow(instance_double).to receive(:expire_fragment).with('/products/index.json')
      Fabricate(:product).run_callbacks(:commit)
    end
  end

  describe "after_destroy" do
    it "should expire the cache when after_commit is called" do
      instance_double = instance_double(ActionController::Base)

      allow(ActionController::Base).to receive(:new).and_return(instance_double)
      allow(instance_double).to receive(:expire_fragment).with('/products/index.json')
      Fabricate(:product).run_callbacks(:destroy)
    end
  end
end
```
