# Deploy checklist (когда будет доступ к её GitHub)

Это специальный "profile README" репо - его имя должно СОВПАДАТЬ с её GitHub handle. То есть если handle `tatiana-griniuk`, репо должен называться `tatiana-griniuk` и быть публичным.

## Identity проверка

- [ ] В README заменить все `tatiana-griniuk` на её реальный handle
- [ ] Email `griniuktatiana@gmail.com` - реальный
- [ ] LinkedIn URL - реальный
- [ ] Portfolio URL - после деплоя сайта, подставить реальный Vercel URL

## GitHub

1. Создать публичный репо `github.com/<её-handle>/<её-handle>` (ИМЕННО такое имя, иначе README не покажется на профиле)
2. Локально
   ```
   cd tatiana-griniuk-profile
   git init
   git branch -M main
   git add .
   git -c user.name="Tatiana Griniuk" -c user.email="<её email>" commit -m "initial"
   git remote add origin https://github.com/<её-handle>/<её-handle>.git
   git push -u origin main
   ```

3. Открыть github.com/<её-handle> - README должен появиться на главной странице профиля

## Что ещё проверить на профиле

- [ ] Profile photo обновить (та же что на сайте и Upwork)
- [ ] Bio под фото "QA Automation Engineer | Magento 2 & E-commerce"
- [ ] Email публичный если готова принимать на него
- [ ] Location Wroclaw, Poland
- [ ] Website URL - её портфолио
- [ ] Pinned repos - закрепить qa-automation-samples и qa-portfolio
