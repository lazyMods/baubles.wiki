Baubles add 7 bauble slots separated by type.

```java
public enum BaubleType {
   AMULET(0),
   RING(1,2),
   BELT(3),
   TRINKET(0,1,2,3,4,5,6),
   HEAD(4),
   BODY(5),
   CHARM(6);
   
   (…)
}
```

Each type is valid to the slot with the same ID;

* RING: Goes on slot 1 and 2;
* TRINKET: Can be applied on all slots;
