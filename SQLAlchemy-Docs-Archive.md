This article is used to list the Official Guides articles and other resources related to Query With ORM in SQLAlchemy.

I started this blog to help archive the docs through my SQLAlchemy learning process. The complexity of the framework often leads to me forgetting key concepts or features. This can waste valuable time searching through documentation only to find information I've already encountered.

# Joins

## SQLAlchemy Unified Tutorial

[SQLAlchemy Unified Tutorial - Working With ORM Objects](https://docs.sqlalchemy.org/en/20/tutorial/orm_related_objects.html#)

Mentioned some of ORM query techniques, but not at length. Including:

- ORM Join Basic
- Loader Strategy

## SQLAlchemy ORM Guide

[SQLAlchemy ORM - ORM Query Guide](https://docs.sqlalchemy.org/en/20/orm/queryguide/index.html)

This series is tailored for SQLAlchemy ORM, thus contains more various examples, some of the content is duplicated with previous guide. This guide including:

- [Join With Relationship](https://docs.sqlalchemy.org/en/20/tutorial/orm_related_objects.html#using-relationships-to-join)
- [Usage of Aliased](https://docs.sqlalchemy.org/en/20/orm/queryguide/select.html#selecting-orm-aliases)
- `Aliased` In ORM _(Will be slightly different from SQLAlchemy Core)_
- [Relationship-generated WHERE](https://docs.sqlalchemy.org/en/20/orm/queryguide/select.html#orm-queryguide-relationship-operators)
- [Hybrid Attributes](https://docs.sqlalchemy.org/en/20/orm/extensions/hybrid.html#reusing-hybrid-properties-across-subclasses) Something like `@property` in Python, but more integrated with SQLAlchemy and have more functionality.

# Others

- [Global WHERE Clauses](https://docs.sqlalchemy.org/en/20/orm/session_events.html#adding-global-where-on-criteria) May be useful when implementing soft-delete.
- [SQLAlchemy JSON - Mutable Dict](https://docs.sqlalchemy.org/en/20/orm/extensions/mutable.html#module-sqlalchemy.ext.mutable)
- [Beaware of SQLAlchemy JSON Type](https://amercader.net/blog/beware-of-json-fields-in-sqlalchemy/)


-----

> Please make good use of _Table Of Content_ provided in the left side of official documentation.