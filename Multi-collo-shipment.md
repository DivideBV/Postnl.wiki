To create a multi-collo shipment (a shipment composed of multiple parcels), create a `Shipment` for each parcel and connect them using a `Group`.
Each `Shipment` must have its own unique barcode. The MainBarcode of the group must be the same for all shipments of the group.

## Example

See [README.md](../blob/master/README.md) for basic usage.

```php
use DivideBV\Postnl\Postnl;
use DivideBV\Postnl\ComplexTypes;

// Create a client object, addresses etc...
$client = new Postnl(...);

$num_collo = 2;

// Parcel 1 of 2.
$barcode1 = $client->generateBarcodeByDestination(...);
$shipment1 = ComplexTypes\Shipment::create()
    ->setBarcode($barcode1);
    // Set product code, address, dimension, etc...
$group1 = ComplexTypes\Group::create()
    ->setGroupSequence(1)
    ->setGroupCount($num_collo)
    ->setGroupType('03')
    ->setMainBarcode($barcode1);
$shipment1->setGroups(new ComplexTypes\ArrayOfGroup([$group1]));
$result1 = $client->generateLabel($shipment1);

// Parcel 2 of 2.
$barcode2 = $client->generateBarcodeByDestination(...);
$shipment2 = ComplexTypes\Shipment::create()
    ->setBarcode($barcode2);
    // Set product code, address, dimension, etc...
$group2 = ComplexTypes\Group::create()
    ->setGroupSequence(2)
    ->setGroupCount($num_collo)
    ->setGroupType('03')
    ->setMainBarcode($barcode1);
$shipment2->setGroups(new ComplexTypes\ArrayOfGroup([$group2]));
$result2 = $client->generateLabel($shipment2);

// Save labels from both results...
```