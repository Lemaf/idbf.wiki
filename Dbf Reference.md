# Dbf Reference

---

## Constructor


### Dbf(fileName)

* **String** *fileName*

## Methods

---

### forEach(iterator)

* **Function** *iterator* function(err, record, index, next)

 * *err* some error in dbf
 * *record* DBF Record or null when end iteration
 * *index* DBF Index or null when end iteration
 * *next* Function to call next record or null when end iteration

---

### get(index,  callback)

* **Integer** *index* 0-indexed record
* **Function** *callback* function(err, record)
 * *err* error or null when no error
 * *record* DBF Record
