# Random forest from scratch in Python

`from sklearn.ensemble import RandomForestClassifier` is one line. This is what happens behind it, in about 200 lines of plain Python.

## The forest, tree by tree

| Function | Job |
|---|---|
| `gini_index`, `entropy_split` | Measure how mixed a group is |
| `get_split` | Try a few random features and keep the best question |
| `build_tree`, `split` | Ask questions until the groups are clean or small |
| `subsample` | Give each tree its own random sample (bagging) |
| `bagging_predict` | Let the trees vote |
| `cross_validation_split` | Test on data the forest has not seen |

## Run it

Set `filename` near the end of [`main.py`](main.py) to your CSV. No header row, numbers in every column, and the class in the last one. I used a heart disease dataset.

```bash
pip install numpy
python main.py
```

It tries forests of 1, 5, 10, 15, 20 and 25 trees, and prints the score for each fold and the mean accuracy.

I left my questions in the comments ("cant understand this"), next to the answers I found. The structure follows the classic tutorial style of [Machine Learning Mastery](https://machinelearningmastery.com/implement-random-forest-scratch-python/).

**Next:** gradient boosting, k-means and a small neural network.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
