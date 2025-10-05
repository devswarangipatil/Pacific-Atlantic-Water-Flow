# Pacific-Atlantic-Water-Flow

There is an m x n rectangular island that borders both the Pacific Ocean and Atlantic Ocean. The Pacific Ocean touches the island's left and top edges, and the Atlantic Ocean touches the island's right and bottom edges.

The island is partitioned into a grid of square cells. You are given an m x n integer matrix heights where heights[r][c] represents the height above sea level of the cell at coordinate (r, c).

The island receives a lot of rain, and the rain water can flow to neighboring cells directly north, south, east, and west if the neighboring cell's height is less than or equal to the current cell's height. Water can flow from any cell adjacent to an ocean into the ocean.

Return a 2D list of grid coordinates result where result[i] = [ri, ci] denotes that rain water can flow from cell (ri, ci) to both the Pacific and Atlantic oceans.


class Solution(object):
    def pacificAtlantic(self, heights):
        m, n = len(heights), len(heights[0])
        pacific = [[False for _ in range(n)] for _ in range(m)]
        atlantic = [[False for _ in range(n)] for _ in range(m)]

        for i in range(m):
            pacific[i][0] = True
            atlantic[i][n - 1] = True
        for j in range(n):
            pacific[0][j] = True
            atlantic[m - 1][j] = True

        updated = True

        while updated:
            updated = False
            for i in range(m):
                for j in range(n):
                    if not pacific[i][j]:
                        if i > 0 and pacific[i - 1][j] and heights[i][j] >= heights[i - 1][j]:
                            pacific[i][j] = True
                            updated = True
                        elif i < m - 1 and pacific[i + 1][j] and heights[i][j] >= heights[i + 1][j]:
                            pacific[i][j] = True
                            updated = True
                        elif j > 0 and pacific[i][j - 1] and heights[i][j] >= heights[i][j - 1]:
                            pacific[i][j] = True
                            updated = True
                        elif j < n - 1 and pacific[i][j + 1] and heights[i][j] >= heights[i][j + 1]:
                            pacific[i][j] = True
                            updated = True

                    if not atlantic[i][j]:
                        if i > 0 and atlantic[i - 1][j] and heights[i][j] >= heights[i - 1][j]:
                            atlantic[i][j] = True
                            updated = True
                        elif i < m - 1 and atlantic[i + 1][j] and heights[i][j] >= heights[i + 1][j]:
                            atlantic[i][j] = True
                            updated = True
                        elif j > 0 and atlantic[i][j - 1] and heights[i][j] >= heights[i][j - 1]:
                            atlantic[i][j] = True
                            updated = True
                        elif j < n - 1 and atlantic[i][j + 1] and heights[i][j] >= heights[i][j + 1]:
                            atlantic[i][j] = True
                            updated = True

        result = []
        for i in range(m):
            for j in range(n):
                if pacific[i][j] and atlantic[i][j]:
                    result.append([i, j])

        return result
