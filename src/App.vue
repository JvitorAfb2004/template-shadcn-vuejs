<script setup>
import { ref } from 'vue'

// Componentes UI essenciais disponíveis
import { Button } from "./components/ui/button";
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from "./components/ui/card";
import { Input } from "./components/ui/input";
import { Label } from "./components/ui/label";
import { Textarea } from "./components/ui/textarea";
import { Badge } from "./components/ui/badge";
import { Separator } from "./components/ui/separator";
import { Dialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle, DialogTrigger } from "./components/ui/dialog";
import { Checkbox } from "./components/ui/checkbox";
import { Switch } from "./components/ui/switch";
import { Progress } from "./components/ui/progress";

// Estados reativos
const isOpen = ref(false)
const progressValue = ref(33)
const switchValue = ref(false)
const checkboxValue = ref(false)
</script>

<template>
  <div class="min-h-screen bg-background">
    <!-- Header simples -->
    <header class="border-b p-4">
      <h1 class="text-2xl font-bold">Template Vue + shadcn/ui</h1>
      <p class="text-muted-foreground">Componentes essenciais prontos para uso</p>
    </header>

    <!-- Conteúdo principal -->
    <main class="container mx-auto p-8 space-y-8">
      <h1 class="text-4xl font-bold text-center mb-8">Componentes UI Essenciais</h1>
      
      <!-- Seção de Botões -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Botões</h2>
        <div class="flex gap-4 flex-wrap">
          <Button>Padrão</Button>
          <Button variant="secondary">Secundário</Button>
          <Button variant="outline">Outline</Button>
          <Button variant="destructive">Destrutivo</Button>
          <Button variant="ghost">Ghost</Button>
          <Button variant="link">Link</Button>
        </div>
      </section>

      <!-- Seção de Cards -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Cards</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          <Card>
            <CardHeader>
              <CardTitle>Título do Card</CardTitle>
              <CardDescription>Descrição do card com informações importantes</CardDescription>
            </CardHeader>
            <CardContent>
              <p>Conteúdo do card aqui. Este é um exemplo de como usar os componentes de card.</p>
            </CardContent>
            <CardFooter>
              <Button>Ação</Button>
            </CardFooter>
          </Card>
          
          <Card>
            <CardHeader>
              <CardTitle>Outro Card</CardTitle>
              <CardDescription>Mais um exemplo de card</CardDescription>
            </CardHeader>
            <CardContent>
              <p>Conteúdo do segundo card.</p>
            </CardContent>
          </Card>
        </div>
      </section>

      <!-- Seção de Formulários -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Formulários</h2>
        <div class="max-w-md space-y-4">
          <div>
            <Label for="email">Email</Label>
            <Input id="email" type="email" placeholder="seu@email.com" />
          </div>
          <div>
            <Label for="message">Mensagem</Label>
            <Textarea id="message" placeholder="Digite sua mensagem aqui..." />
          </div>
          <Button>Enviar</Button>
        </div>
      </section>

      <!-- Seção de Badges -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Badges</h2>
        <div class="flex gap-2 flex-wrap">
          <Badge>Padrão</Badge>
          <Badge variant="secondary">Secundário</Badge>
          <Badge variant="destructive">Destrutivo</Badge>
          <Badge variant="outline">Outline</Badge>
        </div>
      </section>

      <!-- Seção de Dialog -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Dialog</h2>
        <Dialog>
          <DialogTrigger asChild>
            <Button>Abrir Dialog</Button>
          </DialogTrigger>
          <DialogContent>
            <DialogHeader>
              <DialogTitle>Confirmação</DialogTitle>
              <DialogDescription>
                Tem certeza que deseja continuar? Esta ação não pode ser desfeita.
              </DialogDescription>
            </DialogHeader>
            <DialogFooter>
              <Button variant="outline">Cancelar</Button>
              <Button>Confirmar</Button>
            </DialogFooter>
          </DialogContent>
        </Dialog>
      </section>


      <!-- Seção de Formulários Avançados -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Formulários Avançados</h2>
        <div class="max-w-md space-y-6">
          <div class="flex items-center space-x-2">
            <Checkbox id="terms" v-model:checked="checkboxValue" />
            <Label for="terms">Aceito os termos e condições</Label>
          </div>
          
          <div class="flex items-center space-x-2">
            <Switch id="notifications" v-model:checked="switchValue" />
            <Label for="notifications">Receber notificações</Label>
          </div>
          
          <div class="space-y-2">
            <Label>Progresso: {{ progressValue }}%</Label>
            <Progress :value="progressValue" class="w-full" />
          </div>
        </div>
      </section>

      <!-- Seção de Separador -->
      <section class="space-y-4">
        <h2 class="text-2xl font-semibold">Separador</h2>
        <div class="space-y-4">
          <p>Conteúdo antes do separador</p>
          <Separator />
          <p>Conteúdo depois do separador</p>
        </div>
      </section>
    </main>
  </div>
</template>


