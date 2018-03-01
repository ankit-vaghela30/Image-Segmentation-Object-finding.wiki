```python
import json

datasets = ['00.00.test', '00.01.test', '01.00.test', '01.01.test', '02.00.test', '02.01.test', '03.00.test', '04.00.test', '04.01.test']

submission = []

for dataset in datasets:
  result = {'dataset': dataset, 'regions': [{'coordinates': [[0, 0], [0, 1]]}]}
  submission.append(result)

with open('submission.json', 'w') as f:
f.write(json.dumps(submission))
```