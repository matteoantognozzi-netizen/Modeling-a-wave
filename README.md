import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

L = 1.0
N = 50
numPoints = 1000
x = np.linspace(0, L, numPoints)
tVals = np.linspace(0, 2*np.pi, 300)

def triangleWave(xValues, L, A=1):
    f = [] 
    for x in xValues:
        if L / 4 <= x <= L / 2:
            value = ((4 * x / L) - 1) * A
        elif L / 2 <= x <= 3 * L / 4:
            value = (3 - (4 * x / L)) * A
        else:
            value = 0
        f.append(value)
    return np.array(f)

def squareWave(xValues, L, A=1):
    f = []
    for x in xValues:
        if x < L / 2:
            value = A
        else:
            value = 0
        f.append(value)
    return np.array(f)

def sineWave(xValues, L, A=1):
    f = []
    for x in xValues:
        value = A * np.sin(N * np.pi * x / L)
        f.append(value)
    return np.array(f)

f = triangleWave(x, L, A=1)
#f = squareWave(x, L, A=1)
#f = sineWave(x, L, A=1)

def calcAn(n, xValues, fValues, L):
    total = 0.0
    dx = xValues[1] - xValues[0]
    for i in range(len(xValues)):
        xi = xValues[i]
        fi = fValues[i]
        sinTerm = np.sin(n * np.pi * xi / L)
        total += fi * sinTerm * dx
    An = (2 / L) * total
    return An

AnList = []
for n in range(1, N + 1):
    An = calcAn(n, x, f, L)
    AnList.append(An)

def standingWave(xValues, t, AnList, L):
    y = []
    for i in range(len(xValues)):
        xi = xValues[i]
        yi = 0.0
        for n in range(1, len(AnList) + 1):
            An = AnList[n - 1]
            k = n * np.pi / L
            omega = n * 2 * np.pi
            yi += An * np.sin(k * xi) * np.cos(omega * t)
        y.append(yi)
    return np.array(y)

fig, ax = plt.subplots(figsize=(8, 4))

initialY = standingWave(x, 0, AnList, L)
line, = ax.plot(x, initialY, label="Reconstructed Wave", lw=2)

ax.set_xlim(0, L)
ax.set_ylim(-1.2, 1.2)
ax.set_title(f"Standing Wave as Sum of {N} Harmonics")
ax.set_xlabel("Position x")
ax.set_ylabel("Displacement y")
ax.legend()

def animate(t):
    y = standingWave(x, t, AnList, L)
    line.set_ydata(y)
    return line,

ani = FuncAnimation(fig, animate, frames=tVals, interval=30, blit=True)
plt.show()
