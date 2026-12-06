# INVEST Review

The imported stories are independent vertical slices. `Lock and confirm appointment booking` must remain testable as one booking outcome; slot locking and confirmation are acceptance steps rather than separate technical layers.

If it grows beyond one sprint, split it into `reserve an available slot` and `confirm a reserved slot with a reference`, each with user-visible value. Keep API, UI, and database work inside each story rather than creating technical-layer stories.

Story points represent relative complexity, uncertainty, and effort. They are not hours: a 5-point story is not a promise of five hours, and team velocity is learned from completed points.
