Make sure to take a look, and feel free to open an issue if you don't agree with the change.

### 8.0.0 
* Multiframework: 6, 7 & 8 supported
* New CI/CD using Github actions

### 8.0.0 (preview)
* Dropped support for netstandard. All the target frameworks are now "net8.0".

### 7.2.0
Breaking changes! Only if you customized internal components. Otherwise it should work out of the box.

* IMapContext.TrackChange was removed an the EF specific code was moved to new mappers in Mappers.EntityFramework.

* Added new concept: Bind. It is a mapping as a single expression created specially for Projections. Now Projections has features similar to Mapping, like inheritance and property renaming. The idea is to fix some bugs and extend it even more. 

### 7.1.6
* UseDetached() marked as obsolete. Please use UseMapper() instead.
* Internal EF classes renamed: e.g. EFMapper is now EntityMapper. That might break something if the library has been extended/hacked.
* Profile management configuration refactor.
* MapParameters updated: 
  - Upsert -> MissingRootBehavior
  - AddAggregations -> MissingAggregationBehavior
  - AssociateExistingCompositions -> ExistingCompositionBehavior
Added CompositeCollectionBehavior.

### 7.1.5
* [NotMapped] won't be handled anymore. Please replace it by [MapIgnore]. Also .NotMapped() fluent extension was changed to .Ignore().
