# BookLeaf C++ Wiki

## Correctness

This table lists various input decks and the expected summary results.

| Input deck      | End timestep | End time        | Internal energy | Kinetic energy | Total energy     | L1 norm        |
| --------------- | ------------ | --------------- | --------------- | -------------- | ---------------- | -------------- |
| sod_lag_small   | 384          | 2.009440590e+01 | 3.2566e+03      | 1.8087e+02     | 3.4375e+03       | 5.19756949e-03 |
| sod_lag_large   | 8090         |                 | 3.2557e+03      | 1.8177e+02     | 3.4375e+03       |                |
| sod_eul_small   | 384          | 2.009440590e+01 | 3.2526e+03      | 1.7946e+02     | 3.4321e+03       | 6.74455780e-03 |
| sod_eul_large   | 3925         |                 | 3.2529e+03      | 1.8191e+02     | 3.4348e+03       |                |
| sedov_lag_small | 334          | 1.004013001e+00 | 1.7988e-01      | 6.6821e-02     | 2.4670e-01       | n/a            |
| sedov_eul_small | 489          | 1.002728225e+00 | 1.1059e-01      | 4.6590e-02     | 1.5718e-01       | n/a            |
| noh_small       | 3748         | 6.001546922e-01 | 2.5679e-01      | 1.3569e-01     | 3.9248e-01       | n/a            |
| noh_large       | 75869        | 6.000018020e-01 | 2.5154e-01      | 1.4115e-01     | 3.9269e-01       | n/a            |