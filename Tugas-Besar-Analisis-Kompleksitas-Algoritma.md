Perhitungan Biaya Laundry vs Cuci Sendiri Menggunakan Pendekatan Iteratif dan Rekursif

```python
import pandas as pd
import time
import matplotlib.pyplot as plt

df_cuci_sendiri = pd.read_csv('/content/cuci_sendiri.csv')
df_laundry = pd.read_csv('/content/laundry.csv')
```
```python
df_cuci_sendiri
```
Output
```python
-----------------------------------------------------------------
|    Metode   | Biaya | Efisiensi Waktu | Frekuensi | Kapasitas |
|---------------------------------------------------------------|
|Cuci Sendiri | 14275 |        91       |     2     |     7     |
|Cuci Sendiri | 11514 |       105       |     3     |     3     |
|Cuci Sendiri | 13958 |        73       |     4     |     6     |
|Cuci Sendiri | 9206  |        97       |     2     |     8     |    
|Cuci Sendiri | 12328 |        82       |     2     |     4     |
|............ | ..... | ............... | ......... | ......... |
|Cuci Sendiri | 11521 |       119       |     2     |     8     |
|Cuci Sendiri | 11497 |       118       |     4     |     6     |
|Cuci Sendiri | 11235 |        85       |     3     |     6     |
|Cuci Sendiri | 13303 |       118       |     3     |     7     |
|Cuci Sendiri | 9052  |       110       |     5     |     4     |
-----------------------------------------------------------------
```
```python
df_laundry
```
Output
```python
-------------------------------------------------------------
|  Metode | Biaya | Efisiensi Waktu | Frekuensi | Kapasitas |
|-----------------------------------------------------------|
| Laundry | 32708 |        45       |     5     |     11    |
| Laundry | 26619 |        23       |     7     |     6     |
| Laundry | 38128 |        45       |     9     |     10    |
| Laundry | 33337 |        48       |     5     |     9     |
| Laundry | 21400 |        30       |     9     |     10    |
| ....... | ..... | ............... | ......... | ......... |
| Laundry | 29463 |        22       |     10    |     6     |
| Laundry | 26077 |        32       |     6     |     10    |
| Laundry | 24271 |        35       |     10    |     12    |
| Laundry | 35934 |        24       |     10    |     9     |
| Laundry | 38803 |        38       |     9     |     7     |
-------------------------------------------------------------
```

```python
# Define iterative and recursive functions for a computation (e.g., factorial)
def iterative_function(data):
    result = []
    for x in data:
        total = 1
        for i in range(1, x + 1):
            total *= i
        result.append(total)
    return result

def recursive_function(x):
    if x == 0 or x == 1:
        return 1
    else:
        return x * recursive_function(x - 1)

# Function to measure running time for both methods
def measure_running_time(data, method):
    start_time = time.time()
    if method == "iterative":
        iterative_function(data)
    elif method == "recursive":
        [recursive_function(x) for x in data]
    end_time = time.time()
    return end_time - start_time
```

```python
# Prepare the data for testing (taking a subset of 'Efisiensi Waktu' column)
data_laundry = df_laundry["Efisiensi Waktu"].tolist()
data_cuci_sendiri = df_cuci_sendiri["Efisiensi Waktu"].tolist()

# To avoid very large factorial computations, limit the data to small numbers for factorial testing
limited_data_laundry = [min(x, 12) for x in data_laundry]  # Limit to 12 to avoid excessive computation
limited_data_cuci_sendiri = [min(x, 12) for x in data_cuci_sendiri]

# Measure running time
laundry_iterative_time = measure_running_time(limited_data_laundry, "iterative")
laundry_recursive_time = measure_running_time(limited_data_laundry, "recursive")
cuci_sendiri_iterative_time = measure_running_time(limited_data_cuci_sendiri, "iterative")
cuci_sendiri_recursive_time = measure_running_time(limited_data_cuci_sendiri, "recursive")

# Collect results
results = {
    "Method": ["Iterative", "Recursive"],
    "Laundry Time (s)": [laundry_iterative_time, laundry_recursive_time],
    "Cuci Sendiri Time (s)": [cuci_sendiri_iterative_time, cuci_sendiri_recursive_time],
}
```

```python
methods = results["Method"]
laundry_times = results["Laundry Time (s)"]
cuci_sendiri_times = results["Cuci Sendiri Time (s)"]

plt.plot(methods, laundry_times, marker="o", label="Laundry", color="purple")
plt.plot(methods, cuci_sendiri_times, marker="o", label="Cuci Sendiri", color="pink")

plt.ylabel("Running Time (s)")
plt.title("Comparison of Running Time (Iterative vs Recursive)")
plt.legend()
plt.grid(True)

description = (
    f"\nIterative Method:\n"
    f"- Laundry: {laundry_iterative_time:.6f} seconds\n"
    f"- Cuci Sendiri: {cuci_sendiri_iterative_time:.6f} seconds\n\n"
    f"Recursive Method:\n"
    f"- Laundry: {laundry_recursive_time:.6f} seconds\n"
    f"- Cuci Sendiri: {cuci_sendiri_recursive_time:.6f} seconds"
)
plt.show()

print(description)
```
Output
```python
![image](https://github.com/user-attachments/assets/019ae316-3c08-4f17-91a1-71d961db81e1)
Iterative Method:
- Laundry: 0.000122 seconds
- Cuci Sendiri: 0.000125 seconds

Recursive Method:
- Laundry: 0.000293 seconds
- Cuci Sendiri: 0.000195 seconds
```

```python
# Plot the results
methods = results["Method"]
laundry_times = results["Laundry Time (s)"]
cuci_sendiri_times = results["Cuci Sendiri Time (s)"]

x = range(len(methods))
plt.bar(x, laundry_times, width=0.4, label="Laundry", align="center", color="purple")
plt.bar([p + 0.4 for p in x], cuci_sendiri_times, width=0.4, label="Cuci Sendiri", align="center", color="pink")

plt.xticks([p + 0.2 for p in x], methods)
plt.ylabel("Running Time (s)")
plt.title("Comparison of Running Time (Iterative vs Recursive)")
plt.legend()
description = (
    f"\nIterative Method:\n"
    f"- Laundry: {laundry_iterative_time:.6f} seconds\n"
    f"- Cuci Sendiri: {cuci_sendiri_iterative_time:.6f} seconds\n\n"
    f"Recursive Method:\n"
    f"- Laundry: {laundry_recursive_time:.6f} seconds\n"
    f"- Cuci Sendiri: {cuci_sendiri_recursive_time:.6f} seconds"
)
plt.show()

print(description)
```
Output
![image](https://github.com/user-attachments/assets/b6e6efb8-8aa2-4ef4-8f70-7dcdabf217ee)
```python
Iterative Method:
- Laundry: 0.000122 seconds
- Cuci Sendiri: 0.000125 seconds

Recursive Method:
- Laundry: 0.000293 seconds
- Cuci Sendiri: 0.000195 seconds
```

```python
# Memisahkan data berdasarkan metode
laundry_data = df_laundry
cuci_sendiri_data = df_cuci_sendiri

total_biaya_laundry = laundry_data["Biaya"].sum()
total_biaya_cuci_sendiri = cuci_sendiri_data["Biaya"].sum()

rata_rata_waktu_laundry = laundry_data["Efisiensi Waktu"].mean()
rata_rata_waktu_cuci_sendiri = cuci_sendiri_data["Efisiensi Waktu"].mean()

# Menampilkan hasil analisis
print("\nAnalisis Biaya dan Waktu:")
print(f"Total Biaya Laundry: Rp{total_biaya_laundry}")
print(f"Total Biaya Cuci Sendiri: Rp{total_biaya_cuci_sendiri}")
print(f"Rata-rata Waktu Laundry: {rata_rata_waktu_laundry:.2f} menit")
print(f"Rata-rata Waktu Cuci Sendiri: {rata_rata_waktu_cuci_sendiri:.2f} menit")

# Analisis Efisiensi
print("\nRekomendasi Berdasarkan Efisiensi:")
if total_biaya_laundry < total_biaya_cuci_sendiri:
    print("Metode Laundry lebih hemat biaya.")
else:
    print("Metode Cuci Sendiri lebih hemat biaya.")

if rata_rata_waktu_laundry < rata_rata_waktu_cuci_sendiri:
    print("Metode Laundry lebih efisien waktu.")
else:
    print("Metode Cuci Sendiri lebih efisien waktu.")
```
Output
```python
Analisis Biaya dan Waktu:
Total Biaya Laundry: Rp2262730
Total Biaya Cuci Sendiri: Rp1033073
Rata-rata Waktu Laundry: 39.70 menit
Rata-rata Waktu Cuci Sendiri: 94.71 menit

Rekomendasi Berdasarkan Efisiensi:
Metode Cuci Sendiri lebih hemat biaya.
Metode Laundry lebih efisien waktu.
```

```python
# Analisis Iteratif dan Rekursif

def total_iteratif(data, kolom):
    total = 0
    for nilai in data[kolom]:
        total += nilai
    return total

def total_rekursif(data, kolom, index=0):
    if index == len(data):
        return 0
    return data[kolom].iloc[index] + total_rekursif(data, kolom, index + 1)

# Menghitung total biaya dan waktu menggunakan metode iteratif
iteratif_biaya_laundry = total_iteratif(laundry_data, "Biaya")
iteratif_biaya_cuci_sendiri = total_iteratif(cuci_sendiri_data, "Biaya")
iteratif_waktu_laundry = total_iteratif(laundry_data, "Efisiensi Waktu")
iteratif_waktu_cuci_sendiri = total_iteratif(cuci_sendiri_data, "Efisiensi Waktu")

# Menghitung total biaya dan waktu menggunakan metode rekursif
rekursif_biaya_laundry = total_rekursif(laundry_data, "Biaya")
rekursif_biaya_cuci_sendiri = total_rekursif(cuci_sendiri_data, "Biaya")
rekursif_waktu_laundry = total_rekursif(laundry_data, "Efisiensi Waktu")
rekursif_waktu_cuci_sendiri = total_rekursif(cuci_sendiri_data, "Efisiensi Waktu")

# Menampilkan hasil analisis iteratif dan rekursif
print("\nHasil Analisis Iteratif dan Rekursif:")
print(f"Iteratif Total Biaya Laundry: Rp{iteratif_biaya_laundry}")
print(f"Rekursif Total Biaya Laundry: Rp{rekursif_biaya_laundry}")
print(f"Iteratif Total Biaya Cuci Sendiri: Rp{iteratif_biaya_cuci_sendiri}")
print(f"Rekursif Total Biaya Cuci Sendiri: Rp{rekursif_biaya_cuci_sendiri}")
print(f"Iteratif Total Waktu Laundry: {iteratif_waktu_laundry} menit")
print(f"Rekursif Total Waktu Laundry: {rekursif_waktu_laundry} menit")
print(f"Iteratif Total Waktu Cuci Sendiri: {iteratif_waktu_cuci_sendiri} menit")
print(f"Rekursif Total Waktu Cuci Sendiri: {rekursif_waktu_cuci_sendiri} menit")

```
Output
```python

_biaya_laundry = total_rekursif(laundry_data, "Biaya")
rekursif_biaya_cuci_sendiri = total_rekursif(cuci_sendiri_data, "Biaya")
rekursif_waktu_laundry = total_rekursif(laundry_data, "Efisiensi Waktu")
rekursif_waktu_cuci_sendiri = total_rekursif(cuci_sendiri_data, "Efisiensi Waktu")

# Menampilkan hasil analisis iteratif dan rekursif
print("\nHasil Analisis Iteratif dan Rekursif:")
print(f"Iteratif Total Biaya Laundry: Rp{iteratif_biaya_laundry}")
print(f"Rekursif Total Biaya Laundry: Rp{rekursif_biaya_laundry}")
print(f"Iteratif Total Biaya Cuci Sendiri: Rp{iteratif_biaya_cuci_sendiri}")


Hasil Analisis Iteratif dan Rekursif:
Iteratif Total Biaya Laundry: Rp2262730
Rekursif Total Biaya Laundry: Rp2262730
Iteratif Total Biaya Cuci Sendiri: Rp1033073
Rekursif Total Biaya Cuci Sendiri: Rp1033073
Iteratif Total Waktu Laundry: 2938 menit
Rekursif Total Waktu Laundry: 2938 menit
Iteratif Total Waktu Cuci Sendiri: 7198 menit
Rekursif Total Waktu Cuci Sendiri: 7198 menit
```

```python
# Function to calculate total cost iteratively
def total_biaya_iteratif(df_cuci_sendiri, df_laundry):
    total_cuci_sendiri = 0
    total_laundry = 0

    # Calculate total cost for Cuci Sendiri
    for index, row in df_cuci_sendiri.iterrows():
        total_cuci_sendiri += row['Biaya']

    # Calculate total cost for Laundry
    for index, row in df_laundry.iterrows():
        total_laundry += row['Biaya']

    return total_cuci_sendiri, total_laundry

# Recursive function to calculate total cost
def total_biaya_rekursif(df_cuci_sendiri, index=0):
    if index >= len(df_cuci_sendiri):
        return 0
    return df_cuci_sendiri[index][1] + total_biaya_rekursif(df_cuci_sendiri, index + 1)

def total_biaya_laundry_rekursif(df_laundry):
    return total_biaya_rekursif(df_laundry.values.tolist())

# Calculate total costs using iterative approach
total_cuci_sendiri_iteratif, total_laundry_iteratif = total_biaya_iteratif(df_cuci_sendiri, df_laundry)

# Calculate total costs using recursive approach
total_cuci_sendiri_rekursif = total_biaya_rekursif(df_cuci_sendiri.values.tolist())
total_laundry_rekursif = total_biaya_laundry_rekursif(df_laundry)

# Display results
print(f"Total Biaya Cuci Sendiri (Iteratif): {total_cuci_sendiri_iteratif}")
print(f"Total Biaya Laundry (Iteratif): {total_laundry_iteratif}")
print(f"Total Biaya Cuci Sendiri (Rekursif): {total_cuci_sendiri_rekursif}")
print(f"Total Biaya Laundry (Rekursif): {total_laundry_rekursif}")

# Compare results
print("\nPerbandingan Biaya:")
if total_cuci_sendiri_iteratif < total_laundry_iteratif:
    print("Cuci Sendiri lebih murah (Iteratif).")
elif total_cuci_sendiri_iteratif > total_laundry_iteratif:
    print("Laundry lebih murah (Iteratif).")
else:
    print("Biaya Cuci Sendiri dan Laundry sama (Iteratif).")

if total_cuci_sendiri_rekursif < total_laundry_rekursif:
    print("Cuci Sendiri lebih murah (Rekursif).")
elif total_cuci_sendiri_rekursif > total_laundry_rekursif:
    print("Laundry lebih murah (Rekursif).")
else:
    print("Biaya Cuci Sendiri dan Laundry sama (rekursif).")
```
Output
```python
Total Biaya Cuci Sendiri (Iteratif): 1033073
Total Biaya Laundry (Iteratif): 2262730
Total Biaya Cuci Sendiri (Rekursif): 1033073
Total Biaya Laundry (Rekursif): 2262730

Perbandingan Biaya:
Cuci Sendiri lebih murah (Iteratif).
Cuci Sendiri lebih murah (Rekursif).
```

```python
# Fungsi iteratif dan rekursif untuk menghitung total waktu
def total_waktu_iteratif(df):
    if 'Efisiensi Waktu' in df.columns:
        return sum(df['Efisiensi Waktu'])
    else:
        return 0

def total_waktu_rekursif(data_list):
    if len(data_list) == 0:
        return 0
    return data_list[0] + total_waktu_rekursif(data_list[1:])

# Data ukuran sampel
ukuran_data = [10, 20, 50, 100, 150]  # Sampel ukuran data

# Variabel untuk menyimpan hasil waktu eksekusi
waktu_iteratif = [[] for _ in range(5)]  # List untuk 5 iterasi iteratif
waktu_rekursif = [[] for _ in range(5)]  # List untuk 5 iterasi rekursif

for n in ukuran_data:
    # Potong data sesuai ukuran
    df_cs = df_cuci_sendiri.iloc[:n].copy()
    df_l = df_laundry.iloc[:n].copy()

    for i in range(5):
        # Waktu eksekusi metode iteratif
        start_time = time.time()
        total_cs_iteratif = total_waktu_iteratif(df_cs)
        total_l_iteratif = total_waktu_iteratif(df_l)
        end_time = time.time()
        waktu_iteratif[i].append(end_time - start_time)

        # Waktu eksekusi metode rekursif
        start_time = time.time()
        if 'Efisiensi Waktu' in df_cs.columns:
            total_cs_rekursif = total_waktu_rekursif(df_cs['Efisiensi Waktu'].values.tolist())
        else:
            total_cs_rekursif = 0
        if 'Efisiensi Waktu' in df_l.columns:
            total_l_rekursif = total_waktu_rekursif(df_l['Efisiensi Waktu'].values.tolist())
        else:
            total_l_rekursif = 0
        end_time = time.time()
        waktu_rekursif[i].append(end_time - start_time)

# Plot grafik efisiensi waktu untuk setiap eksekusi
plt.figure(figsize=(12, 6))

# Plot masing-masing percobaan iteratif
for i in range(5):
    plt.plot(ukuran_data, waktu_iteratif[i], label=f'Iteratif Run {i+1}', linestyle='-', marker='o')

# Plot masing-masing percobaan rekursif
for i in range(5):
    plt.plot(ukuran_data, waktu_rekursif[i], label=f'Rekursif Run {i+1}', linestyle='--', marker='x')

plt.title('Perbandingan Waktu Eksekusi (Setiap Percobaan)')
plt.xlabel('Ukuran Data (n)')
plt.ylabel('Waktu Eksekusi (detik)')
plt.legend()
plt.grid(True)
plt.show()
```
Output
![image](https://github.com/user-attachments/assets/be8beeba-b3a3-4d8e-b4dd-fa448b7ed808)


```python
# Fungsi iteratif dan rekursif untuk menghitung total waktu
def total_waktu_iteratif(df):
    if 'Efisiensi Waktu' in df.columns:
        return sum(df['Efisiensi Waktu'])
    else:
        return 0

def total_waktu_rekursif(data_list):
    if len(data_list) == 0:
        return 0
    return data_list[0] + total_waktu_rekursif(data_list[1:])

# Data ukuran sampel
ukuran_data = [10, 20, 50, 100, 150]  # Sampel ukuran data

# Variabel untuk menyimpan hasil waktu eksekusi
waktu_iteratif = [[] for _ in range(5)]  # List untuk 5 iterasi iteratif
waktu_rekursif = [[] for _ in range(5)]  # List untuk 5 iterasi rekursif

for n in ukuran_data:
    # Potong data sesuai ukuran
    df_cs = df_cuci_sendiri.iloc[:n].copy()
    df_l = df_laundry.iloc[:n].copy()

    for i in range(5):
        # Waktu eksekusi metode iteratif
        start_time = time.time()
        total_cs_iteratif = total_waktu_iteratif(df_cs)
        total_l_iteratif = total_waktu_iteratif(df_l)
        end_time = time.time()
        waktu_iteratif[i].append(end_time - start_time)

        # Waktu eksekusi metode rekursif
        start_time = time.time()
        if 'Efisiensi Waktu' in df_cs.columns:
            total_cs_rekursif = total_waktu_rekursif(df_cs['Efisiensi Waktu'].values.tolist())
        else:
            total_cs_rekursif = 0
        if 'Efisiensi Waktu' in df_l.columns:
            total_l_rekursif = total_waktu_rekursif(df_l['Efisiensi Waktu'].values.tolist())
        else:
            total_l_rekursif = 0
        end_time = time.time()
        waktu_rekursif[i].append(end_time - start_time)

# Plot grafik efisiensi waktu untuk metode iteratif
plt.figure(figsize=(12, 6))
for i in range(5):
    plt.plot(ukuran_data, waktu_iteratif[i], label=f'Iteratif Run {i+1}', linestyle='-', marker='o')
plt.title('Waktu Eksekusi Metode Iteratif')
plt.xlabel('Ukuran Data (n)')
plt.ylabel('Waktu Eksekusi (detik)')
plt.legend()
plt.grid(True)
plt.show()

# Plot grafik efisiensi waktu untuk metode rekursif
plt.figure(figsize=(12, 6))
for i in range(5):
    plt.plot(ukuran_data, waktu_rekursif[i], label=f'Rekursif Run {i+1}', linestyle='--', marker='x')
plt.title('Waktu Eksekusi Metode Rekursif')
plt.xlabel('Ukuran Data (n)')
plt.ylabel('Waktu Eksekusi (detik)')
plt.legend()
plt.grid(True)
plt.show()
```
Output
![image](https://github.com/user-attachments/assets/9c00728b-d1d5-45f0-9874-9e7b8e1fa1f6)

![image](https://github.com/user-attachments/assets/0c788697-3e9a-4bc8-8d91-e7c95fa63353)

