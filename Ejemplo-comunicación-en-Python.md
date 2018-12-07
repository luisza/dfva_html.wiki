# Vistas ilustrativas de comunicación con el cliente web

```python
from django.shortcuts import render
from django.views.decorators.csrf import csrf_exempt
from django.http.response import JsonResponse, HttpResponse
import json
import random

# El cliente no soporta protección contra Cross-Site Request Forgery
@csrf_exempt
def autenticar(request):
    if request.method == 'POST':
        return JsonResponse({
            'FueExitosaLaSolicitud': True,
            'TiempoMaximoDeFirmaEnSegundos': 240,
            'TiempoDeEsperaParaConsultarLaFirmaEnSegundos': 2,
            'CodigoDeVerificacion': '07329B',
            'IdDeLaSolicitud': 2,
            'DebeMostrarElError': False,
            'DescripcionDelError': '',
            'ResumenDelDocumento': 'esto es texto para el usuario'

        })

    return render(request, 'autenticar.html')

@csrf_exempt
def firmar(request):
    if request.method == 'POST':
        return JsonResponse({
            'FueExitosaLaSolicitud': True,
            'TiempoMaximoDeFirmaEnSegundos': 240,
            'TiempoDeEsperaParaConsultarLaFirmaEnSegundos': 2,
            'CodigoDeVerificacion': '07329B',
            'IdDeLaSolicitud': 2,
            'DebeMostrarElError': False,
            'DescripcionDelError': '',
            'ResumenDelDocumento': 'esto es texto para el usuario'
        })

    return render(request, 'firmar.html')

def consulte_firma(request):
    x = random.randint(0, 5)
    callback = request.GET.get('callback')
    nd = request.GET.get('_')
    iddetransaccion = request.GET.get('idDeLaSolucitud')
    if x < 4:
        return HttpResponse(
            "%s(%s)" % (
                callback,
                json.dumps(
                    {"ExtensionData": {},
                     "DebeMostrarElError": False,
                     "DescripcionDelError": "",
                     "FueExitosa": False,
                     "SeRealizo": False}
                )
            )
        )
    return HttpResponse(
        "%s(%s)" % (
            callback,
            json.dumps(
                {"ExtensionData": {},
                 "DebeMostrarElError": False,
                 "DescripcionDelError": "",
                 "FueExitosa": True,
                 "SeRealizo": True}
            )
        )
    )
```