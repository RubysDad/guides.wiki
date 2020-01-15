controller:

```
def index
    if params[:whatever]
      @products = Product.cache_whatever(params[:whatever]).page(page).per(per)
    else
      @products = Product.cache_all.page(page).per(per)
    end

    render json: ProductsSerializer.new(@products).serializable_hash
  end
```

model:

```
after_commit :flush_cache

def self.cache_all
  Rails.cache.fetch("products/all") do
    fetch_products
  end
end

def self.cache_whataver(whatever)
  Rails.cache.fetch("products/whatever") do
    fetch_products.whatever(whatever)
  end
end

private

def self.fetch_products
  Product.all
end

def flush_cache
  Rails.cache.delete("products/all")
  Rails.cache.delete("products/whatever")
end
```