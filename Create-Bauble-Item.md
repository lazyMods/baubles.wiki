You have two ways to create a custom Bauble Item. (Example code, no need to exactly replicate)

* 1st: Create one Item that implements **IBauble**;

```java
public class BeltItem extends Item implements IBauble {

    public BeltItem() {
        super(new Item.Properties().group(ItemGroup.REDSTONE));
    }

    @Override
    public BaubleType getBaubleType() {
        return BaubleType.BELT;
    }
}
```

Doing this the API automatically attaches the capabilities needed, but in some cases can create conflicts.

* 2nd: Attach the capability to the item. (Safest)

```java
public class BaubleItem extends Item {

    public BaubleItem() {
        super(new Item.Properties().group(ItemGroup.REDSTONE));
    }

    @Nullable
    @Override
    public ICapabilityProvider initCapabilities(ItemStack stack, @Nullable CompoundNBT nbt) {
        IBauble iBauble = () -> BaubleType.RING;
        return new ICapabilityProvider() {
            private final LazyOptional<IBauble> opt = LazyOptional.of(() -> iBauble);

            @Nonnull
            @Override
            public <T> LazyOptional<T> getCapability(@Nonnull Capability<T> cap, @Nullable Direction side) {
                return BaublesCapabilities.CAPABILITY_ITEM_BAUBLE.orEmpty(cap, opt);
            }
        };
    }
}
```

This is almost the same as the method above but you do it manually.