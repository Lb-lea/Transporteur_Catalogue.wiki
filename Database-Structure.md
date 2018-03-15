# Course
* id
* numero_train
* departure_passage
* arrival_passage
* sillons (file)
* passages (file)
* version
* killed

# Point
* id
* isGare
* nom
* version
* killed

# Passage
* course_id
* point_id
* version
* killed

# Sillon
* id
* version
* killed
* pounts(file)

Version : géré par @Version
Killed : 0 si en activité 1 si supprimé