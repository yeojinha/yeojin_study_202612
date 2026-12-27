Welcome to your new dbt project!

### Using the starter project

Try running the following commands:
- dbt run --profiles-dir .
- dbt test --profiles-dir .

## specify a different profiles.yml file location
- --profiles-dir . tells dbt to look for your profiles.yml file in the current directory. This is useful if you don't want to set up a global profiles.yml file.

### 모델 선택 실행

모델 이름은 `.sql` 확장자를 제외한 파일명입니다. Gold 모델의 실제 이름은 `gold_sales__daily`입니다(밑줄 두 개).

- `dbt run --select +gold_sales__daily --profiles-dir .`: `gold_sales__daily`와 이 모델이 참조하는 상위 모델들을 실행합니다. 예: `bronze_orders` → `silver_orders` → `gold_sales__daily`.
- `dbt run --select bronze_orders+ --profiles-dir .`: `bronze_orders`와 이 모델에 의존하는 하위 모델들을 실행합니다. 예: `bronze_orders` → `silver_orders` → `gold_sales__daily`.

`+`가 모델 이름 앞에 있으면 상위 의존 모델 방향, 뒤에 있으면 하위 의존 모델 방향으로 선택 범위를 확장합니다. 양쪽에 모두 붙이면 상위와 하위 양쪽으로 확장됩니다.

### `--exclude`로 모델 제외하기

`--exclude`는 `--select`로 선택한 범위에서 지정한 모델을 제외합니다.

- `dbt run --select +gold_sales__daily --exclude bronze_orders --profiles-dir .`: `+gold_sales__daily`의 상위 모델과 대상 모델을 선택한 뒤, 그중 `bronze_orders`는 실행하지 않습니다.

제외한 모델이 실행 대상 모델의 의존성이라면, 해당 테이블이나 뷰가 이미 존재해야 후속 모델이 실행될 수 있습니다. `--exclude`는 의존 모델 자체를 자동으로 대체하거나 생성하지 않습니다.

### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [dbt community](https://getdbt.com/community) to learn from other analytics engineers
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices
