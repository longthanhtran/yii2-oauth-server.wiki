To use Resource Filter, within a yii\rest\Controller, prepare a authenticator behaviors array.

```php
use longthanhtran\oauth2\filters\ResourceFilter;

...
    public function behaviors()
    {
        $behaviors = parent::behaviors();
        $behaviors['authenticator'] = [
            'class' => ResourceFilter::class,
        ];

        return $behaviors;
    }
...
```