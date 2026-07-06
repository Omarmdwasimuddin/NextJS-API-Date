## NextJS API---> Date

### Prisma Date Range Filter
![](https://imgur.com/TVV5Y9a.png)

```bash
const readData = await prisma.employee.findMany({
            where: {
                birthday: {
                    gt: new Date("1995-01-01"),
                    lt: new Date("1998-01-01"),
                }
            }
        });
```
---
