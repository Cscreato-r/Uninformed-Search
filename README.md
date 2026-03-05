import time
from collections import deque

N = 8

def is_safe(state, row, col):
    for r in range(len(state)):
        c = state[r]
        if c == col:
            return False
        if abs(c - col) == abs(r - row):
            return False
    return True

def expand(state):
    row = len(state)
    children = []
    for col in range(N):
        if is_safe(state, row, col):
            children.append(state + [col])
    return children

def bfs():
    start = time.time()
    queue = deque([[]])
    nodes = 0

    while queue:
        state = queue.popleft()
        nodes += 1

        if len(state) == N:
            return nodes, time.time() - start

        for child in expand(state):
            queue.append(child)

def dfs():
    start = time.time()
    stack = [[]]
    nodes = 0

    while stack:
        state = stack.pop()
        nodes += 1

        if len(state) == N:
            return nodes, time.time() - start

        for child in expand(state):
            stack.append(child)

def dls(limit):
    start = time.time()
    stack = [([],0)]
    nodes = 0

    while stack:
        state, depth = stack.pop()
        nodes += 1

        if len(state) == N:
            return nodes, time.time() - start

        if depth < limit:
            for child in expand(state):
                stack.append((child, depth+1))

def iddfs():
    start = time.time()
    nodes = 0

    for limit in range(N+1):
        stack = [([],0)]

        while stack:
            state, depth = stack.pop()
            nodes += 1

            if len(state) == N:
                return nodes, time.time() - start

            if depth < limit:
                for child in expand(state):
                    stack.append((child, depth+1))

if __name__ == "__main__":

    bfs_nodes, bfs_time = bfs()
    dfs_nodes, dfs_time = dfs()
    dls_nodes, dls_time = dls(8)
    iddfs_nodes, iddfs_time = iddfs()

    print("\nPerformance Comparison (Eight Queens)\n")
    print("{:<10} {:<18} {:<10}".format("Algorithm","Nodes Expanded","Time (s)"))
    print("-"*40)
    print("{:<10} {:<18} {:.6f}".format("BFS", bfs_nodes, bfs_time))
    print("{:<10} {:<18} {:.6f}".format("DFS", dfs_nodes, dfs_time))
    print("{:<10} {:<18} {:.6f}".format("DLS", dls_nodes, dls_time))
    print("{:<10} {:<18} {:.6f}".format("IDDFS", iddfs_nodes, iddfs_time))
