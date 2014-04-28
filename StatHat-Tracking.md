A stat tracking library has been created for use in message broker producers and consumers.
https://github.com/DoSomething/mb-stat-tracker

## Add via Composer
Add to a project through Composer in the composer.json:
```
{
  "require": {
    "dosomething/mb-stat-tracker": "v0.0.2"
  }
}
```
(Note: v0.0.2 is the latest update as of 4/21/14)

StatHat allows you to report and track values that are averaged over an aggregate, or increment a counter over time.

## Usage
```
use DoSomething\MBStatTracker\StatHat;

// Create StatHat object. Include the account EZ key and the base of the stat name.
$statHat = new StatHat($stathat_ez_key, 'stat-name-base:');

// Set to TRUE in order for stats to be reported.
$statHat->setIsProduction(TRUE);

// If necessary, set the secondary stat name to report to. Multiple stat
// names can be reported to at a single time. Something like the following
// would report stats to:
//   stat-name-base: stat name 1
//   stat-name-base: stat name 2
//   stat-name-base: stat name 3
$statHat->addStatName('stat name 1');
$statHat->addStatName('stat name 2');
$statHat->addStatName('stat name 3');

// To increment the counter to the stat name.
$statHat->reportCount($count);
```
* The `$count` doesn't necessarily need to be 1. If you give it a count of 5, it'll add to the total count on StatHat by 5.
```
// To report a value to the stat name.
$statHat->reportValue($value);
```
* To report different stats to different stat names, create different instances of the StatHat object.
```
$sh1A = new StatHat($ez_key, 'stat-base-1');
$sh1A->addStatName('name A');
$sh1B = new StatHat($ez_key, 'stat-base-1');
$sh1B->addStatName('name B');
$sh2 = new StatHat($ez_key, 'stat-base-2');
$sh2->addStatName('name name name');
```

## Checking Reports
After logging into the StatHat account, reported stats can be viewed here: https://www.stathat.com/v/stats