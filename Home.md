Welcome to the QL4BIM wiki!
A mini manual for QL4BIM is comming soon. Until this, try these queries:

query 1:
entities = ImportModel ("C:\temp\AC11-Institute-Version4.ifc")
walls = TypeFilter (entities is IfcWall)

query 2:
entities = ImportModel ("C:\temp\AC11-Institute-Version4.ifc")
a[entity|open] = Deassociater (entities.HasOpenings)
b[entity|open|fill] = Deassociater (a, [open].HasFillings)
c[entity|fill] = Projector (b, [entity], [fill])
d[wall|door] = TypeFilter (c, [entity] is IfcWall, [fill] is IfcDoor)
e[wall|door] = AttributeFilter (d, [door].OverallHeight >= 2000)

query 3:
entities = ImportModel("C:\temp\AC11-Institute-Version4.ifc")
slabs = TypeFilter(entities is IfcSlab)
walls = TypeFilter(entities is IfcWall)
a[slab|wall] = Touches(slabs, walls)
b[slab|wall] = BelowRelaxed(slabs, walls)