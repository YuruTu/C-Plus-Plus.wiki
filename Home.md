# 快速排序
## 简介
&emsp;&emsp;快速排序是一种非常高效的排序算法，它使用了分治策略来递归地排序数组的不同部分。快速排序的核心在于它的**原地(partition)**函数，这个函数是算法性能的关键所在。
## 原地区分函数的工作原理：

1. **选择枢轴(Pivot)：**
   快速排序首先从数组中选择一个元素作为枢轴（pivot）。枢轴的选择可以是数组中的任何元素，如第一个元素、最后一个元素、中间元素或随机元素。枢轴的好坏直接影响到快速排序的效率。

2. **重新排序：**
   接下来，原地区分函数会重新排列数组中的元素，使得比枢轴小的所有元素都移动到枢轴的左边，而比枢轴大的所有元素都移动到右边。枢轴元素最终位于其最终位置，并且在这个位置左边的每一个元素都不大于枢轴，右边的每一个元素都不小于枢轴。

3. **递归排序：**
   排序后，枢轴元素将数组分为两部分。算法递归地在枢轴的左右两边执行相同的操作，直到所有元素都正确排序。

## 时间复杂度分析
### 最优时间复杂度
在最优情况下，每次划分将数组近乎均等地分为两部分，即每次选择的枢纽（pivot）都位于数组的中间位置。这种情况下，快速排序的时间复杂度为 $O(n \log n)$，具体分析如下：

1. **每次划分的复杂度**：将长度为 \(n\) 的数组分成两部分，平均需要 \(O(n)\) 的时间。
2. **递归调用的次数**：每次划分后，问题规模减半，总共递归调用 $log n$ 次。

综合起来，最优时间复杂度为 $O(n \log n)$。

### 平均时间复杂度
快速排序的平均时间复杂度也为 $O(n \log n)$。在所有可能的输入序列中，大多数情况下，枢纽能将数组均匀划分为两个部分，因此其平均性能接近于最优情况。

### 最坏时间复杂度
在最坏情况下，每次选择的枢纽都是当前数组中的最小值或最大值，这会导致数组划分非常不均匀，即一个部分包含 $n-1$ 个元素，另一个部分包含 0 个元素。这种情况下，快速排序的时间复杂度为 $O(n^2)$，具体分析如下：

1. **每次划分的复杂度**：每次划分的时间复杂度仍然是 $O(n)$。
2. **递归调用的次数**：由于每次只减少一个元素，总共需要递归调用 $n$ 次。

综合起来，最坏时间复杂度为 $O(n^2)$。

### 复杂度总结

- **最优时间复杂度**：$O(n \log n)$
- **平均时间复杂度**：$O(n \log n)$
- **最坏时间复杂度**：$O(n^2)$

## 总结
&emsp;&emsp;快速排序时间复杂度并不稳定，但数据量较大时我们可能需要一种更为稳定的排序算法——比如归并排序
## CPP实现及验证
```cpp

#include <cmath>
#include <iostream>
#include <list>
#include <numeric>
#include <queue>
#include <string>
#include <unordered_map>
#include <vector>
#include <cassert>
#include <algorithm>

namespace impl {

/**
 * @brief 以最后一个元素为基准对数组进行排序
 * @details
 * 此函数以最后一个元素为基准，将基准元素放置在已排序数组中的正确位置，并将所有小于基准的元素（小于基准的元素）放置在基准的左侧，将所有大于基准的元素放置在基准的右侧
 * @tparam T 数组类型
 * @param arr 包含用户指定内容的数组
 * @param low 数组的第一个点（起始索引）
 * @param high 数组的最后一个点（结束索引）
 * @returns 较小元素的索引
 */
template <typename T>
int partition(std::vector<T>& arr, const int low, const int high) {
    T pivot = arr[high];  // 以最后一个元素作为枢轴
    int i = low -1;    // 较小元素的索引

    for (int j = low; j < high; j++) {
        // 如果当前元素小于或等于枢轴
        if (arr[j] <= pivot) {
            ++i;
            std::swap(arr[i], arr[j]);
        }
    }

    std::swap(arr[i + 1], arr[high]);
    return (i + 1);
}

template <typename T>
void quick_sort(std::vector<T>& arr, const int low, const int high) {
    if (low < high) {
        int p = impl::partition<T>(arr, low, high);

        quick_sort(arr, low, p - 1);
        quick_sort(arr, p + 1, high);
    }
}

}  // namespace impl

int main() {
    std::vector<int> arr = {1, 7, 5, 9, 10, 11};
    std::vector<int> test_arr = arr;
    impl::quick_sort(arr, 0, arr.size() - 1);
    std::sort(test_arr.begin(), test_arr.end(),
               [](int a, int b) { return a < b; });
    std::cout << "test result:" << std::endl;
    for (int i = 0; i < arr.size(); ++i) {
        std::cout << arr[i] << " ";
        assert(arr[i] == test_arr[i]);
    }
}

```