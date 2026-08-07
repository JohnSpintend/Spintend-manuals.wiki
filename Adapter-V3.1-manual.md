**Adapter V3.1 manual**

Adapter V3.1 is a minor hardware upgrade to the Adapter V3, the changes are:

1. Add high side P-MOS switch for users' step down convertor, to make the convertor be ON/OFF synchronized with VESC controller. High side switch eliminated the the ground-looping risk.
2. Add a 4.2V enable pin for users' step down convertor, if the convertor has a enable pin,  can make the convertor to be ON/OFF synchronized with VESC controller.
3. Change to step-down convertor for onboard 5V, no over-heating LDO issue now.
4. Deleted the 3.3V/5V selecting switch of the hall/throttle supply, only supply with 5V now, since the 3.3V rarely been used.

The V3.0 and V3.1 are firmware compatible.

So this page just illustrates the new feature of the V3.1:





**For the other articles please refer the V3 manual** :

https://github.com/JohnSpintend/Spintend-manuals/wiki/Adapter-V3-manual

# See also

[Main Page](https://github.com/JohnSpintend/Spintend-manuals/wiki)