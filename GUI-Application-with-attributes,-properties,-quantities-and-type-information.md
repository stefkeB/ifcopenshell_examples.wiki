# Getting a step further

In this example, we will expand on our [Basic GUI example](Basic-GUI-example), using the same PyQt5 libraries. In our main `__init__` method, we want to display everything we can think of for a single object: properties, quantities, the type and also the core attributes. To keep it convenient, we will put that in a second `QTreeWidget`.

```python
	def __init__(self):
		QWidget.__init__(self)
		# Prepare Tree Widgets in a stretchable layout
		vbox = QVBoxLayout()
		self.setLayout(vbox)
		# Object Tree
		self.object_tree = QTreeWidget()
		vbox.addWidget(self.object_tree)
		self.object_tree.setColumnCount(3)
		self.object_tree.setHeaderLabels(["Name", "Class", "ID"])
```

This was what we already had before. We now add the possibility to select multiple objects, by setting the `SelectionModel` to `ExtendedSelection` and by linking any change of our selection to a new `.add_data` method.

```python
		self.object_tree.setSelectionMode(QAbstractItemView.ExtendedSelection)
		self.object_tree.selectionModel().selectionChanged.connect(self.add_data)
```

And then we add a second `QTreeWidget` and add it inside the same vertical layout, so everything stretches nicely.

```python
		# Property Tree
		self.property_tree = QTreeWidget()
		vbox.addWidget(self.property_tree)
		self.property_tree.setColumnCount(3)
		self.property_tree.setHeaderLabels(["Name", "Value", "ID/Type"])
```

The `load_file` and `add_object_in_tree` and even the `main` methods are exactly the same.

## Fill the second tree

For the second tree, we create a new `add_data` method, which has no particular arguments, as it will retrieve the selection from the first tree automatically. In this method, we clear the tree, so it is ready to be filled in again, based on the current selection. As we may have multiple items selected, we run through all of them in a `for` loop.


```python
	def add_data(self):
		self.property_tree.clear()
		items = self.object_tree.selectedItems()
		for item in items:
```

We then check the string in the third column, that is `item.text(2)` since we always count from zero. If it is empty, there is nothing we can do but `break`. Otherwise, we assume that it contains a `GUID` (normally the `.GlobalId` attribute that the object has inherited from `IfcRoot`. `.by_guid()` can be used to retrieve the actual entity from the IFC file. Again, break when we have no result.

```python
			# the GUID is in the third column
			buffer = item.text(2)
			if not buffer:
				break
			# find the related object in our IFC file
			ifc_object = self.ifc_file.by_guid(buffer)
			if ifc_object is None:
				break
```

Beware that this code will only work for so-called `rooted` classes. So we may eventually add additional support for other classes.

When we test the application now, we get the second tree, but it is still empty.

![Second Tree Empty Window](https://github.com/stefkeB/ifcopenshell_examples/blob/main/GUI/ifc_treeviewer2_empty.png)

## Filling the second tree