# Python-52
Write a Python program to create a backup of a SQLite database.
import sqlite3
import io

conn = sqlite3.connect('mydatabase.db')

with io.open('clientes_dump.sql', 'w', encoding='utf-8') as f:
    for linha in conn.iterdump():
        f.write('%s\n' % linha)

print('Backup performed successfully.')
print('Saved as clientes_dump.sql')

conn.close()

Output:
Backup performed successfully.
Saved as clientes_dump.sql
