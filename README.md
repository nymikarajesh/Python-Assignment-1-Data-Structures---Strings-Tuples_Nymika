# Python-Assignment-1-Data-Structures---Strings-Tuples_Nymika
 Data Structures - Strings &amp; Tuples 

# ---------- 1. String Concatenation ----------
string1 = "Hello "
string2 = input("Enter your Name: ")
result = string1 + string2
print(result)

string3 = ", welcome to Python programming"
result = result + string3
print(result)

# ---------- 2. String Slicing and Indexing ----------
print("\na. First character:", result[0])
print("b. Last character:", result[-1])
print("c. First 5 characters:", result[:5])
print("d. Last 11 characters:", result[-11:])
print("e. Reversed string:", result[::-1])

# rfind gets the last "Python", so it still works if the name contains "Python"
start = result.rfind("Python")
print("f. Sliced word:", result[start:start + len("Python")])

# ---------- 3. String Methods ----------
strM = "Python beginner tutorial"
print("\na. Uppercase:", strM.upper())
print("b. Lowercase:", strM.lower())
print("c. Capitalized:", strM.capitalize())
print("d. Count of 't':", strM.count("t"))
print("e. After replace:", strM.replace("Python", "Machine Learning"))

# ---------- Tuples ----------
t1 = (10, 20, 30)
t2 = (40, 50, 60)

t_combine = t1 + t2
print("\na. Combined tuple:", t_combine)
print("b. Repeated 3 times:", t_combine * 3)
print("c. 3rd element:", t_combine[2])
print("d. First three elements:", t_combine[:3])
print("e. Last three elements:", t_combine[-3:])
