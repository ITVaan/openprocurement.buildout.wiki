In most cases need create new type of tender with new procurementMethodType.

If you need insert new type of tender, then:
* create [__init__,py](https://github.com/ITVaan/openprocurement.tender.newopeneu/blob/master/openprocurement/tender/newopeneu/__init__.py) in low level package. Load new tender, and scan new views.
* create [setup.py](https://github.com/ITVaan/openprocurement.tender.competitivedialogue/blob/master/setup.py). Main in setup it's entry_points, best example in [competitivedialogue](https://github.com/ITVaan/openprocurement.tender.competitivedialogue)

Tests settings.

For run test, you need:
* add **test** to setup extras_require;
* create own [buildout.cfg](https://github.com/ITVaan/openprocurement.tender.competitivedialogue/blob/master/buildout.cfg)