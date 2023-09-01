# ReferenceTable
- Create reference Table

# ManagerFile
- Create Manager file. Path: ```backend/src/manager/```, Name: ```[topic_description]_manager.py```
- Mark who is responsible for the file
- Import needed reference: Django models: ```from django.db import models```, Abstrect models: ```from backend.models import GroupTable, DataTable, DataExtensionTable```, General manager: ```from backend.src.auxiliary.manager import GeneralManager```

## GroupTable
- Define the class name and let them inherit from the GroupTable ```[TopicDescription]Group(GroupTable):```
- Define Model attributes
- Add manager as property
- Define ```__str__``` methode
- Import group table into ```backend/models/__init__.py```

## DataTable
- Define the class name and let them inherit from the DataTable ```[TopicDescription](DataTable):```
- Define Model attributes
- Add group_object as property
- Define ```__str__``` methode
- Import data table into ```backend/models/__init__.py```

## DataExtensionTable
- 

## ManagerClass
- Define the class name and let them inherit from the GeneralManager ```[TopicDescription]Manager(GeneralManager):```
- Define ```group_model, data_model, data_extension_model_list``` attributes
- Import manager into ```backend/src/manager/__init__.py```

## IntermediateClass
- 