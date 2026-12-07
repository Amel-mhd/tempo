<template>


  <main class="admin-hours-page">


    <section class="page-shell">


      <!-- HEADER -->


      <header class="topbar">


        <div>


          <p class="eyebrow">Suivi des vacations</p>


          <h1>Pointages</h1>


          <p class="subtitle">


            Consultez et gérez les vacations de vos employés.


          </p>


        </div>


        <button


          type="button"


          class="add-button"


          @click="openAddVacation"


        >


          + Ajouter une vacation


        </button>


        <button
          type="button"
          class="overtime-button"
          @click="openAddOvertime"
        >
          + Ajouter des heures supplémentaires
        </button>


      </header>


      <!-- AJOUT MANUEL -->


      <section


        v-if="showAddVacation"


        class="add-card"


      >


        <div class="add-header">


          <div>


            <p class="small-eyebrow">Administration</p>


            <h2>Ajouter une vacation</h2>


          </div>


          <button


            type="button"


            class="close-button"


            @click="closeAddVacation"


          >


            ×


          </button>


        </div>


        <p class="add-description">


          Ajoutez manuellement une vacation à un employé.


        </p>


        <div class="form-field">


          <label>Employé</label>


          <select


            v-model="newEmployeeId"


            @change="onNewEmployeeChange"


          >


            <option value="">


              Sélectionner un employé


            </option>


            <option


              v-for="employee in employees"


              :key="employee.id"


              :value="employee.id"


            >


              {{ employee.first_name }}


              {{ employee.last_name }}


            </option>


          </select>


        </div>


        <div


          v-if="newEmployeeId"


          class="form-field"


        >


          <label>Poste</label>


          <select


            v-model="newPostId"


            @change="onNewPostChange"


          >


            <option value="">


              Sélectionner un poste


            </option>


            <option


              v-for="assignment in availableAssignments"


              :key="assignment.post_id"


              :value="assignment.post_id"


            >


              {{ serviceLabel(assignment.post.service_type) }}


              ·


              {{ assignment.post.site_name }}


              —


              {{ formatMoney(effectiveRate(assignment)) }}


            </option>


          </select>


          <p


            v-if="availableAssignments.length === 0"


            class="field-help error-text"


          >


            Cet employé n'a aucun poste affecté.


          </p>


        </div>


        <div


          v-if="newPostId"


          class="form-field"


        >


          <label>Date de la vacation</label>


          <input


            v-model="newWorkDate"


            type="date"


          />


        </div>


        <!-- NOUVEAUX SITES DYNAMIQUES -->

        <div
          v-if="selectedNewPost?.dynamic_config"
          class="form-field"
        >
          <label>Vacation</label>

          <div class="vacation-selector">
            <button
              v-for="vacation in dynamicAdminVacations"
              :key="vacation.type"
              type="button"
              class="vacation-choice"
              :class="{
                active: newVacationType === vacation.type
              }"
              @click="newVacationType = vacation.type"
            >
              <span class="choice-icon">
                {{
                  selectedNewPost.service_type === 'cleaning'
                    ? '✨'
                    : vacation.type === 'soir'
                      ? '🌙'
                      : '☀️'
                }}
              </span>

              <span>
                <strong>{{ vacation.label }}</strong>

                <small>
                  {{
                    vacation.time
                      ? vacation.time.slice(0, 5).replace(':', 'h')
                      : 'Horaire non configuré'
                  }}
                </small>
              </span>
            </button>
          </div>

          <p
            v-if="newWorkDate && !dynamicAdminWorkingDay"
            class="field-help error-text"
          >
            Aucune vacation prévue pour cette date.
          </p>
        </div>

        <!-- SÉCURITÉ -->


        <div


          v-if="


            selectedNewPost &&


            !selectedNewPost.dynamic_config &&
            selectedNewPost.service_type === 'security'


          "


          class="form-field"


        >


          <label>Vacation</label>


          <div class="vacation-selector">


            <button


              type="button"


              class="vacation-choice"


              :class="{ active: newVacationType === 'midi' }"


              @click="newVacationType = 'midi'"


            >


              <span class="choice-icon">☀️</span>


              <span>


                <strong>Midi</strong>


                <small>11h45</small>


              </span>


            </button>


            <button


              type="button"


              class="vacation-choice"


              :class="{ active: newVacationType === 'soir' }"


              @click="newVacationType = 'soir'"


            >


              <span class="choice-icon">🌙</span>


              <span>


                <strong>Soir</strong>


                <small>18h45</small>


              </span>


            </button>


          </div>


        </div>


        <!-- MÉNAGE -->


        <div


          v-if="


            selectedNewPost &&


            !selectedNewPost.dynamic_config &&
            selectedNewPost.service_type === 'cleaning'


          "


          class="cleaning-info"


        >


          <div class="cleaning-icon">


            ✨


          </div>


          <div>


            <span>Vacation</span>


            <strong>
              {{
                isPortSaintLouisPost(selectedNewPost)
                   ? 'Journée · Ménage'
                  : 'Journée · Ménage'
              }}
            </strong>


          </div>


        </div>


        <!-- RÉCAP -->


        <div


          v-if="selectedAssignment"


          class="add-summary"


        >


          <div>


            <span>Poste</span>


            <strong>


              {{ serviceLabel(selectedAssignment.post.service_type) }}


              ·


              {{ selectedAssignment.post.site_name }}


            </strong>


          </div>


          <div>


            <span>Montant</span>


            <strong>


              {{ formatMoney(
                isPortSaintLouisPost(selectedAssignment.post)
                  ? portSaintLouisAmountForDate(newWorkDate)
                  : effectiveRate(selectedAssignment)
              ) }}


            </strong>


          </div>


        </div>


        <p


          v-if="addVacationError"


          class="form-message error-message"


        >


          {{ addVacationError }}


        </p>


        <p


          v-if="addVacationSuccess"


          class="form-message success-message"


        >


          {{ addVacationSuccess }}


        </p>


        <div class="form-actions">


          <button


            type="button"


            class="cancel-button"


            @click="closeAddVacation"


          >


            Annuler


          </button>


          <button


            type="button"


            class="save-button"


            :disabled="addingVacation"


            @click="addVacation"


          >


            {{


              addingVacation


                ? 'Ajout...'


                : 'Ajouter la vacation'


            }}


          </button>


        </div>


      </section>


      <!-- HEURES SUPPLÉMENTAIRES -->
      <section v-if="showAddOvertime" class="add-card overtime-card">
        <div class="add-header">
          <div>
            <p class="small-eyebrow">Administration</p>
            <h2>Ajouter des heures supplémentaires</h2>
          </div>

          <button
            type="button"
            class="close-button"
            @click="closeAddOvertime"
          >
            ×
          </button>
        </div>

        <p class="add-description">
          Ajoutez des heures exceptionnelles à un employé. Elles seront comptabilisées dans son montant, sans compter comme une vacation.
        </p>

        <div class="form-field">
          <label>Employé</label>
          <select v-model="overtimeEmployeeId">
            <option value="">Sélectionner un employé</option>
            <option
              v-for="employee in employees"
              :key="employee.id"
              :value="employee.id"
            >
              {{ employee.first_name }} {{ employee.last_name }}
            </option>
          </select>
        </div>

        <div class="form-field">
          <label>Date</label>
          <input v-model="overtimeWorkDate" type="date" />
        </div>

        <div class="overtime-grid">
          <div class="form-field">
            <label>Nombre d'heures</label>
            <input
              v-model.number="overtimeHours"
              type="number"
              min="0.25"
              step="0.25"
              placeholder="Ex. 3"
            />
          </div>

          <div class="form-field">
            <label>Taux horaire (€)</label>
            <input
              v-model.number="overtimeHourlyRate"
              type="number"
              min="0"
              step="0.01"
              placeholder="Ex. 15"
            />
          </div>
        </div>

        <div class="form-field">
          <label>Motif</label>
          <textarea
            v-model="overtimeReason"
            rows="3"
            maxlength="300"
            placeholder="Ex. Remplacement exceptionnel"
          ></textarea>
        </div>

        <div v-if="overtimeAmount > 0" class="add-summary">
          <div>
            <span>Heures</span>
            <strong>{{ formatHours(overtimeHours) }}</strong>
          </div>
          <div>
            <span>Montant</span>
            <strong>{{ formatMoney(overtimeAmount) }}</strong>
          </div>
        </div>

        <p v-if="overtimeError" class="form-message error-message">
          {{ overtimeError }}
        </p>

        <p v-if="overtimeSuccess" class="form-message success-message">
          {{ overtimeSuccess }}
        </p>

        <div class="form-actions">
          <button type="button" class="cancel-button" @click="closeAddOvertime">
            Annuler
          </button>

          <button
            type="button"
            class="save-button"
            :disabled="addingOvertime"
            @click="addOvertime"
          >
            {{ addingOvertime ? 'Ajout...' : 'Ajouter les heures' }}
          </button>
        </div>
      </section>


      <!-- RECHERCHE EMPLOYÉ -->

    <section class="employee-search-card">

      <div class="employee-search-box">

        <span class="employee-search-icon">⌕</span>



        <input

          v-model="employeeSearch"

          type="search"

          placeholder="Rechercher un employé..."

          aria-label="Rechercher un employé"

        />



        <button

          v-if="employeeSearch"

          type="button"

          class="employee-search-clear"

          aria-label="Effacer la recherche"

          @click="employeeSearch = ''"

        >

          ×

        </button>

      </div>

    </section>



    <!-- RÉSUMÉ -->


      <section class="global-summary">


        <div>


          <span>Vacations</span>


          <strong>


            {{ validFilteredPunches.length }}


          </strong>


        </div>


        <div>


          <span>Montant</span>


          <strong>


            {{ formatMoney(totalAmount) }}


          </strong>


        </div>


      </section>


      <!-- FILTRES -->


      <section class="filters-card">


        <div class="filter-field month-field">


          <label for="month">Mois</label>


          <input


            id="month"


            v-model="selectedMonth"


            type="month"


          />


        </div>


        <div class="filter-field">


          <label for="employee">Employé</label>


          <select


            id="employee"


            v-model="selectedEmployeeId"


          >


            <option value="">


              Tous les employés


            </option>


            <option


              v-for="employee in employees"


              :key="employee.id"


              :value="employee.id"


            >


              {{ employee.first_name }}


              {{ employee.last_name }}


            </option>


          </select>


        </div>


        <div class="filter-field">


          <label for="post">Poste</label>


          <select


            id="post"


            v-model="selectedPostId"


          >


            <option value="">


              Tous les postes


            </option>


            <option


              v-for="post in posts"


              :key="post.id"


              :value="post.id"


            >


              {{


                post.service_type === 'on_call'


                  ? 'Astreinte'


                  : `${serviceLabel(post.service_type)} · ${post.site_name}`


              }}


            </option>


          </select>


        </div>


        <div class="filter-field">


          <label for="status">Statut</label>


          <select


            id="status"


            v-model="selectedStatus"


          >


            <option value="">


              Tous les statuts


            </option>


            <option value="validated">


              Validé


            </option>


            <option value="contested">


              Contesté


            </option>


          </select>


        </div>


      </section>


      <!-- ÉTATS -->


      <section


        v-if="loading"


        class="state-card"


      >


        Chargement...


      </section>


      <section


        v-else-if="errorMessage"


        class="state-card error"


      >


        {{ errorMessage }}


      </section>


      <section


        v-else-if="employeeSummaries.length === 0"


        class="state-card"


      >


        Aucune vacation enregistrée pour ce mois.


      </section>


      <!-- EMPLOYÉS -->


      <section


        v-else


        class="employee-list"


      >


        <article


          v-for="employee in employeeSummaries"


          :key="employee.id"


          class="employee-card"


        >


          <button


            type="button"


            class="employee-summary"


            @click="toggleEmployee(employee.id)"


          >


            <div class="employee-main">


              <div class="avatar">


                {{ employee.initial }}


              </div>


              <div class="employee-identity">


                <h2>{{ employee.fullName }}</h2>


                <p>{{ employee.postNames }}</p>


              </div>


            </div>


            <div class="employee-stats">


              <div>


                <span>Aujourd'hui</span>


                <strong>{{ employee.todayLabel }}</strong>


              </div>


              <div>


                <span>Ce mois</span>


                <strong>{{ employee.monthLabel }}</strong>


              </div>


              <div class="employee-amount-card">
              <span>À PAYER</span>

            <strong class="employee-amount-value">
            {{ formatMoney(employee.totalAmount) }}
            </strong>

             <small>Total ce mois</small>
            </div>


            </div>


            <span class="arrow">


              {{


                expandedEmployeeId === employee.id


                  ? '⌃'


                  : '⌄'


              }}


            </span>


          </button>


          <!-- DÉTAILS -->


          <div


            v-if="expandedEmployeeId === employee.id"


            class="details"


          >


            <article


              v-for="punch in employee.punches"


              :key="punch.id"


              class="punch-row"


              :class="{


                contested: punch.status === 'contested'


              }"


            >


              <div class="punch-top">


                <div>


                  <strong class="punch-date">


                    {{ formatDate(punch.work_date) }}


                  </strong>


                  <span class="punch-post">


                    {{ serviceLabel(punch.post.service_type) }}


                    ·


                    {{ punch.post.site_name }}


                  </span>


                </div>


                <span


                  class="status-badge"


                  :class="punch.status"


                >


                  {{ statusLabel(punch.status) }}


                </span>


              </div>


              <div class="vacation-line">


                <div class="vacation-name">


                  <span class="vacation-icon">


                    {{ vacationIcon(punch.vacation_type) }}


                  </span>


                  <div>


                    <span>


                      {{


                        punch.vacation_type === 'astreinte'


                          ? 'Astreinte'


                          : 'Vacation'


                      }}


                    </span>


                    <strong


                      v-if="punch.vacation_type !== 'astreinte'"


                    >


                      {{ punchDurationLabel(punch) }}


                    </strong>


                  </div>


                </div>


                <strong


                  class="rate"


                  :class="{


                    crossed: punch.status === 'contested'


                  }"


                >


                  {{ formatMoney(punch.applied_rate) }}


                </strong>


              </div>


              <div class="time-grid">


                <div>


                  <span>Prévu</span>


                  <strong>


                    {{


                      punch.scheduled_time


                        ? formatScheduledTime(punch.scheduled_time)


                        : '—'


                    }}


                  </strong>


                </div>


                <div>


                  <span>Enregistré</span>


                  <strong>


                    {{


                      punch.vacation_type === 'astreinte'


                        ? 'Automatique'


                        : formatPunchTime(punch.punched_at)


                    }}


                  </strong>


                </div>


              </div>


              <!-- CONTESTÉ -->


              <div


                v-if="punch.status === 'contested'"


                class="contested-message"


              >


                <div class="contested-message-icon">!</div>


                <div>


                  <strong>Vacation contestée</strong>


                  <p>


                    Cette vacation n'est pas comptabilisée


                    dans le montant.


                  </p>


                </div>


              </div>


              <!-- ACTIONS -->


              <div


                v-if="punch.vacation_type !== 'astreinte'"


                class="punch-actions"


              >


                <button


                  v-if="punch.status !== 'contested'"


                  type="button"


                  class="contest-button"


                  :disabled="updatingPunchId === punch.id"


                  @click="contestPunch(punch)"


                >


                  {{


                    updatingPunchId === punch.id


                      ? 'Modification...'


                      : 'Contester la vacation'


                  }}


                </button>


                <div


                  v-else


                  class="contested-actions"


                >


                  <button


                    type="button"


                    class="restore-button"


                    :disabled="updatingPunchId === punch.id"


                    @click="restorePunch(punch)"


                  >


                    {{


                      updatingPunchId === punch.id


                        ? 'Modification...'


                        : 'Rétablir'


                    }}


                  </button>


                  <button


                    type="button"


                    class="delete-button"


                    :disabled="updatingPunchId === punch.id"


                    @click="deletePunch(punch)"


                  >


                    <span class="trash-icon">⌫</span>


                    Supprimer


                  </button>


                </div>


              </div>


            </article>

            <!-- HEURES SUPPLÉMENTAIRES -->

            <article
              v-for="extraHour in employee.extraHours"
              :key="`extra-hour-${extraHour.id}`"
              class="punch-row extra-hour-row"
            >
              <div class="punch-top">
                <div>
                  <strong class="punch-date">
                    {{ formatDate(extraHour.work_date) }}
                  </strong>
                  <span class="punch-post">Heures supplémentaires</span>
                </div>

                <span class="status-badge validated">Validé</span>
              </div>

              <div class="vacation-line">
                <div class="vacation-name">
                  <span class="vacation-icon">⏱️</span>
                  <div>
                    <span>Heures supplémentaires</span>
                    <strong>
                      {{ formatHours(extraHour.hours) }} × {{ formatMoney(extraHour.hourly_rate) }}/h
                    </strong>
                  </div>
                </div>

                <strong class="rate">
                  {{ formatMoney(extraHour.amount) }}
                </strong>
              </div>

              <div class="extra-hour-reason">
                <span>Motif</span>
                <strong>{{ extraHour.reason }}</strong>
              </div>
            </article>

          </div>


        </article>


      </section>


    </section>


    <!-- POPUP CONTESTATION -->



  <div



    v-if="punchToContest"



    class="delete-modal-overlay"



    @click.self="closeContestModal"



  >



    <section



      class="delete-modal contest-modal"



      role="dialog"



      aria-modal="true"



      aria-labelledby="contest-modal-title"



    >



      <div class="delete-modal-icon contest-modal-icon">!</div>


      <p class="delete-modal-eyebrow">Contestation</p>


      <h2 id="contest-modal-title">Contester cette vacation ?</h2>


      <p class="delete-modal-description">



        Vérifiez les informations avant de confirmer la contestation.



      </p>


      <div class="delete-modal-info">



        <div>



          <span>Vacation</span>



          <strong>{{ vacationLabel(punchToContest.vacation_type) }}</strong>



        </div>


        <div>



          <span>Date</span>



          <strong>{{ formatDate(punchToContest.work_date) }}</strong>



        </div>


        <div>



          <span>Montant</span>



          <strong>{{ formatMoney(punchToContest.applied_rate) }}</strong>



        </div>



      </div>


      <div class="delete-modal-warning contest-modal-warning">



        <strong>Vacation contestée</strong>



        <span>



          Cette vacation ne sera plus comptabilisée dans le montant.



        </span>



      </div>


      <div class="delete-modal-actions">



        <button



          type="button"



          class="modal-cancel-button"



          :disabled="contestingPunch"



          @click="closeContestModal"



        >



          Annuler



        </button>


        <button



          type="button"



          class="modal-contest-button"



          :disabled="contestingPunch"



          @click="confirmContestPunch"



        >



          {{ contestingPunch ? 'Contestation...' : 'Contester' }}



        </button>



      </div>



    </section>



  </div>


    <!-- POPUP SUPPRESSION -->



  <div



    v-if="punchToDelete"



    class="delete-modal-overlay"



    @click.self="closeDeleteModal"



  >



    <section class="delete-modal" role="dialog" aria-modal="true" aria-labelledby="delete-modal-title">



      <div class="delete-modal-icon">⌫</div>


      <p class="delete-modal-eyebrow">Suppression</p>


      <h2 id="delete-modal-title">Supprimer cette vacation ?</h2>


      <p class="delete-modal-description">



        Vérifiez les informations avant de confirmer la suppression.



      </p>


      <div class="delete-modal-info">



        <div>



          <span>Vacation</span>



          <strong>{{ vacationLabel(punchToDelete.vacation_type) }}</strong>



        </div>


        <div>



          <span>Date</span>



          <strong>{{ formatDate(punchToDelete.work_date) }}</strong>



        </div>


        <div>



          <span>Montant</span>



          <strong>{{ formatMoney(punchToDelete.applied_rate) }}</strong>



        </div>



      </div>


      <div class="delete-modal-warning">



        <strong>Action définitive</strong>



        <span>Cette vacation sera supprimée définitivement.</span>



      </div>


      <div class="delete-modal-actions">



        <button



          type="button"



          class="modal-cancel-button"



          :disabled="deletingPunch"



          @click="closeDeleteModal"



        >



          Annuler



        </button>


        <button



          type="button"



          class="modal-delete-button"



          :disabled="deletingPunch"



          @click="confirmDeletePunch"



        >



          {{ deletingPunch ? 'Suppression...' : 'Supprimer' }}



        </button>



      </div>



    </section>



  </div>


  <AdminBottomNav />


  </main>


</template>


<script setup lang="ts">


import {


  computed,


  onMounted,


  ref,


  watch,


} from 'vue'


import { supabase } from '../lib/supabase'


import AdminBottomNav from '../components/AdminBottomNav.vue'


type ServiceType =


  | 'security'


  | 'cleaning'


  | 'on_call'


type VacationType =


  | 'midi'


  | 'soir'


  | 'jour'


  | 'astreinte'


type PunchStatus =


  | 'validated'


  | 'contested'


interface Employee {


  id: string


  first_name: string


  last_name: string


}


interface Post {


  id: string


  service_type: ServiceType


  site_name: string


  base_rate: number
  active: boolean
  dynamic_config: boolean
  working_days: number[] | null
  vacation_count: number | null
  first_vacation_time: string | null
  second_vacation_time: string | null
  closing_time: string | null


}


interface EmployeePost {


  id: string


  employee_id: string


  post_id: string


  custom_rate: number | null


  active: boolean


  post: Post


}


interface Punch {


  id: string


  employee_id: string


  post_id: string


  vacation_type: VacationType


  work_date: string


  scheduled_time: string | null


  punched_at: string


  applied_rate: number


  status: PunchStatus


  post: Post


}


interface ExtraHour {
  id: string
  employee_id: string
  work_date: string
  hours: number
  hourly_rate: number
  amount: number
  reason: string
  created_at: string
}


interface OnCallAssignment {


  id: string


  employee_id: string


  post_id: string


  daily_rate: number


  started_on: string


  ended_on: string | null


}


const loading = ref(true)


const errorMessage = ref('')


const employees = ref<Employee[]>([])


const posts = ref<Post[]>([])


const employeePosts = ref<EmployeePost[]>([])


const punches = ref<Punch[]>([])


const onCallAssignments = ref<OnCallAssignment[]>([])

const extraHours = ref<ExtraHour[]>([])


const expandedEmployeeId = ref<string | null>(null)


const updatingPunchId = ref<string | null>(null)



const punchToDelete = ref<Punch | null>(null)



const deletingPunch = ref(false)


const punchToContest = ref<Punch | null>(null)



const contestingPunch = ref(false)


const now = new Date()


const selectedMonth = ref(


  `${now.getFullYear()}-${String(


    now.getMonth() + 1


  ).padStart(2, '0')}`


)


const selectedEmployeeId = ref('')


const selectedPostId = ref('')


const selectedStatus = ref('')

const employeeSearch = ref('')


const showAddVacation = ref(false)


const addingVacation = ref(false)


const newEmployeeId = ref('')


const newPostId = ref('')


const newWorkDate = ref('')


const newVacationType =


  ref<VacationType | ''>('')


const addVacationError = ref('')


const addVacationSuccess = ref('')


const showAddOvertime = ref(false)
const addingOvertime = ref(false)
const overtimeEmployeeId = ref('')
const overtimeWorkDate = ref('')
const overtimeHours = ref<number | null>(null)
const overtimeHourlyRate = ref<number | null>(null)
const overtimeReason = ref('')
const overtimeError = ref('')
const overtimeSuccess = ref('')

const overtimeAmount = computed(() => {
  const hours = Number(overtimeHours.value || 0)
  const rate = Number(overtimeHourlyRate.value || 0)
  return Math.round(hours * rate * 100) / 100
})


const getParisDate = () => {


  const parts =


    new Intl.DateTimeFormat(


      'fr-FR',


      {


        timeZone: 'Europe/Paris',


        year: 'numeric',


        month: '2-digit',


        day: '2-digit',


      }


    ).formatToParts(new Date())


  const year =


    parts.find(


      part => part.type === 'year'


    )?.value


  const month =


    parts.find(


      part => part.type === 'month'


    )?.value


  const day =


    parts.find(


      part => part.type === 'day'


    )?.value


  return `${year}-${month}-${day}`


}


const today = computed(() => getParisDate())


const monthStart = computed(() => {


  return `${selectedMonth.value}-01`


})


const monthEnd = computed(() => {


  const [year, month] =


    selectedMonth.value


      .split('-')


      .map(Number)


  const lastDay =


    new Date(


      year,


      month,


      0


    ).getDate()


  return `${selectedMonth.value}-${String(


    lastDay


  ).padStart(2, '0')}`


})


const availableAssignments =


  computed(() => {


    if (!newEmployeeId.value) {


      return []


    }


    return employeePosts.value.filter(


      assignment =>


        assignment.employee_id ===


          newEmployeeId.value &&


        assignment.active &&
        (!assignment.post.dynamic_config ||
          assignment.post.active)


    )


  })


const selectedAssignment =


  computed(() => {


    if (


      !newEmployeeId.value ||


      !newPostId.value


    ) {


      return null


    }


    return (


      employeePosts.value.find(


        assignment =>


          assignment.employee_id ===


            newEmployeeId.value &&


          assignment.post_id ===


            newPostId.value &&


          assignment.active &&
        (!assignment.post.dynamic_config ||
          assignment.post.active)


      ) ?? null


    )


  })


const selectedNewPost =


  computed(() => {


    return selectedAssignment.value?.post ?? null


  })


/* VACATIONS DYNAMIQUES */

interface DynamicAdminVacation {
  type: VacationType
  label: string
  time: string | null
}

const dynamicAdminVacations = computed<DynamicAdminVacation[]>(() => {
  const post = selectedNewPost.value

  if (!post?.dynamic_config) return []

  if (post.vacation_count === 2) {
    return [
      {
        type: 'midi',
        label: 'Vacation 1',
        time: post.first_vacation_time,
      },
      {
        type: 'soir',
        label: 'Vacation 2',
        time: post.second_vacation_time,
      },
    ]
  }

  if (post.vacation_count === 1) {
    return [
      {
        type: 'jour',
        label: 'Vacation',
        time: post.first_vacation_time,
      },
    ]
  }

  return []
})

const dynamicAdminWorkingDay = computed(() => {
  const post = selectedNewPost.value

  if (!post?.dynamic_config) return true
  if (!newWorkDate.value) return false

  const day = new Date(
    `${newWorkDate.value}T12:00:00Z`
  ).getUTCDay()

  return (post.working_days ?? []).includes(day)
})

const effectiveRate = (


  assignment: EmployeePost


) => {


  return Number(


    assignment.custom_rate ??


      assignment.post.base_rate ??


      0


  )


}

const isPortSaintLouisPost = (post: Post | null | undefined) =>
  !post?.dynamic_config &&
  post?.site_name === 'Port-Saint-Louis'

const portSaintLouisAmountForDate = (date: string) => {
  if (!date) return 0
  return new Date(`${date}T12:00:00`).getDay() === 3 ? 45 : 0
}

const punchDurationLabel = (punch: Punch) => {
  if (punch.post.dynamic_config) {
    if (punch.vacation_type === 'midi') {
      return 'Vacation 1'
    }

    if (punch.vacation_type === 'soir') {
      return 'Vacation 2'
    }

    if (punch.vacation_type === 'jour') {
      return 'Vacation'
    }
  }

  if (isPortSaintLouisPost(punch.post)) return 'Vacation ménage'
  return vacationLabel(punch.vacation_type)
}



const openAddOvertime = () => {
  showAddVacation.value = false
  showAddOvertime.value = true
  overtimeEmployeeId.value = ''
  overtimeWorkDate.value = getParisDate()
  overtimeHours.value = null
  overtimeHourlyRate.value = null
  overtimeReason.value = ''
  overtimeError.value = ''
  overtimeSuccess.value = ''
}

const closeAddOvertime = () => {
  showAddOvertime.value = false
  overtimeEmployeeId.value = ''
  overtimeHours.value = null
  overtimeHourlyRate.value = null
  overtimeReason.value = ''
  overtimeError.value = ''
  overtimeSuccess.value = ''
}

const addOvertime = async () => {
  overtimeError.value = ''
  overtimeSuccess.value = ''

  if (!overtimeEmployeeId.value) {
    overtimeError.value = 'Sélectionnez un employé.'
    return
  }

  if (!overtimeWorkDate.value) {
    overtimeError.value = 'Sélectionnez une date.'
    return
  }

  const hours = Number(overtimeHours.value || 0)
  const hourlyRate = Number(overtimeHourlyRate.value || 0)
  const reason = overtimeReason.value.trim()

  if (hours <= 0) {
    overtimeError.value = "Indiquez un nombre d'heures supérieur à 0."
    return
  }

  if (hourlyRate < 0) {
    overtimeError.value = 'Le taux horaire est invalide.'
    return
  }

  if (!reason) {
    overtimeError.value = 'Indiquez un motif.'
    return
  }

  addingOvertime.value = true

  const { error } = await supabase
    .from('extra_hours')
    .insert({
      employee_id: overtimeEmployeeId.value,
      work_date: overtimeWorkDate.value,
      hours,
      hourly_rate: hourlyRate,
      reason,
    })

  addingOvertime.value = false

  if (error) {
    console.error('Erreur ajout heures supplémentaires :', error)
    overtimeError.value = "Impossible d'ajouter les heures supplémentaires."
    return
  }

  overtimeSuccess.value = 'Heures supplémentaires ajoutées avec succès.'
  selectedMonth.value = overtimeWorkDate.value.slice(0, 7)
  await loadData()

  setTimeout(() => {
    closeAddOvertime()
  }, 800)
}


const openAddVacation = () => {


  showAddOvertime.value = false
  showAddVacation.value = true


  newEmployeeId.value = ''


  newPostId.value = ''


  newWorkDate.value = getParisDate()


  newVacationType.value = ''


  addVacationError.value = ''


  addVacationSuccess.value = ''


}


const closeAddVacation = () => {


  showAddVacation.value = false


  newEmployeeId.value = ''


  newPostId.value = ''


  newVacationType.value = ''


  addVacationError.value = ''


  addVacationSuccess.value = ''


}


const onNewEmployeeChange = () => {


  newPostId.value = ''


  newVacationType.value = ''


  addVacationError.value = ''


  addVacationSuccess.value = ''


}


const onNewPostChange = () => {


  addVacationError.value = ''


  addVacationSuccess.value = ''


  if (!selectedNewPost.value) {


    newVacationType.value = ''


    return


  }

  if (selectedNewPost.value.dynamic_config) {
    newVacationType.value =
      selectedNewPost.value.vacation_count === 1
        ? 'jour'
        : ''

    return
  }



  if (


    selectedNewPost.value.service_type ===


    'cleaning'


  ) {


    newVacationType.value = 'jour'


  } else {


    newVacationType.value = ''


  }


}


const addVacation = async () => {


  addVacationError.value = ''


  addVacationSuccess.value = ''


  if (!newEmployeeId.value) {


    addVacationError.value =


      'Sélectionnez un employé.'


    return


  }


  if (!selectedAssignment.value) {


    addVacationError.value =


      'Sélectionnez un poste affecté à cet employé.'


    return


  }


  if (!newWorkDate.value) {


    addVacationError.value =


      'Sélectionnez une date.'


    return


  }


  if (!newVacationType.value) {


    addVacationError.value =


      'Sélectionnez une vacation.'


    return


  }


  const post =


    selectedAssignment.value.post


  let scheduledTime: string | null = null


  if (post.dynamic_config) {

    if (!post.active) {
      addVacationError.value = 'Ce site est désactivé.'
      return
    }

    if (!dynamicAdminWorkingDay.value) {
      addVacationError.value =
        'Aucune vacation prévue pour cette date.'
      return
    }

    const vacation = dynamicAdminVacations.value.find(
      item => item.type === newVacationType.value
    )

    if (!vacation?.time) {
      addVacationError.value =
        'Sélectionnez une vacation valide.'
      return
    }

    scheduledTime = vacation.time

  } else if (post.service_type === 'security') {


    if (newVacationType.value === 'midi') {


      scheduledTime = '11:45:00'


    } else if (


      newVacationType.value === 'soir'


    ) {


      scheduledTime = '18:45:00'


    } else {


      addVacationError.value =


        'Vacation de sécurité invalide.'


      return


    }


  }


  if (


    !post.dynamic_config &&
    post.service_type === 'cleaning' &&


    newVacationType.value !== 'jour'


  ) {


    addVacationError.value =


      'Vacation de ménage invalide.'


    return


  }


  const rate =
    isPortSaintLouisPost(post)
      ? portSaintLouisAmountForDate(newWorkDate.value)
      : effectiveRate(selectedAssignment.value)

  if (isPortSaintLouisPost(post) && rate === 0) {
    addVacationError.value =
      'Port-Saint-Louis est prévu uniquement le mercredi.'
    return
  }


  if (addingVacation.value) return

  addingVacation.value = true

  if (post.dynamic_config) {
    const { data: existing, error: checkError } =
      await supabase
        .from('punches')
        .select('id')
        .eq('employee_id', newEmployeeId.value)
        .eq('post_id', newPostId.value)
        .eq('work_date', newWorkDate.value)
        .eq('vacation_type', newVacationType.value)
        .limit(1)

    if (checkError) {
      addingVacation.value = false
      addVacationError.value =
        'Impossible de vérifier les pointages existants.'
      return
    }

    if (existing?.length) {
      addingVacation.value = false
      addVacationError.value =
        'Cette vacation existe déjà pour cet employé, ce poste et cette date.'
      return
    }
  }


  const { error } =


    await supabase


      .from('punches')


      .insert({


        employee_id:


          newEmployeeId.value,


        post_id:


          newPostId.value,


        vacation_type:


          newVacationType.value,


        work_date:


          newWorkDate.value,


        scheduled_time:


          scheduledTime,


        punched_at:


          new Date().toISOString(),


        applied_rate:


          rate,


        status:


          'validated',


        anomaly_reason:


          null,


      })


  addingVacation.value = false


  if (error) {


    console.error(


      'Erreur ajout vacation :',


      error


    )


    if (error.code === '23505') {


      addVacationError.value =


        'Cette vacation existe déjà pour cet employé, ce poste et cette date.'


    } else {


      addVacationError.value =


        "Impossible d'ajouter la vacation."


    }


    return


  }


  addVacationSuccess.value =


    'Vacation ajoutée avec succès.'


  selectedMonth.value =


    newWorkDate.value.slice(0, 7)


  await loadData()


  setTimeout(() => {


    closeAddVacation()


  }, 800)


}


const loadData = async () => {


  loading.value = true


  errorMessage.value = ''


  const {


    data: employeeData,


    error: employeeError,


  } =


    await supabase


      .from('employees')


      .select(`


        id,


        first_name,


        last_name


      `)


      .order('first_name')


  if (employeeError) {


    console.error(employeeError)


    errorMessage.value =


      'Impossible de charger les employés.'


    loading.value = false


    return


  }


  employees.value =


    (employeeData ?? []) as Employee[]


  const {


    data: postData,


    error: postError,


  } =


    await supabase


      .from('posts')


      .select(`


        id,


        service_type,


        site_name,


        base_rate,
          active,
          dynamic_config,
          working_days,
          vacation_count,
          first_vacation_time,
          second_vacation_time,
          closing_time


      `)


      .eq('active', true)


      .order('site_name')


  if (postError) {


    console.error(postError)


    errorMessage.value =


      'Impossible de charger les postes.'


    loading.value = false


    return


  }


  posts.value =


    (postData ?? []).map(


      (post: any) => ({


        ...post,


        base_rate:


          Number(post.base_rate ?? 0),


      })


    ) as Post[]


  const {


    data: assignmentData,


    error: assignmentError,


  } =


    await supabase


      .from('employee_posts')


      .select(`


        id,


        employee_id,


        post_id,


        custom_rate,


        active,


        post:posts (


          id,


          service_type,


          site_name,


          base_rate,
          active,
          dynamic_config,
          working_days,
          vacation_count,
          first_vacation_time,
          second_vacation_time,
          closing_time


        )


      `)


      .eq('active', true)


  if (assignmentError) {


    console.error(assignmentError)


    errorMessage.value =


      'Impossible de charger les affectations.'


    loading.value = false


    return


  }


  employeePosts.value =


    (assignmentData ?? [])


      .map((assignment: any) => {


        const post =


          Array.isArray(assignment.post)


            ? assignment.post[0]


            : assignment.post


        if (!post) {


          return null


        }


        return {


          id: assignment.id,


          employee_id:


            assignment.employee_id,


          post_id:


            assignment.post_id,


          custom_rate:


            assignment.custom_rate === null


              ? null


              : Number(


                  assignment.custom_rate


                ),


          active:


            assignment.active,


          post: {


            ...post,


            base_rate:


              Number(


                post.base_rate ?? 0


              ),


          },


        }


      })


      .filter(


        (


          assignment


        ): assignment is EmployeePost =>


          assignment !== null


      )


  const {


    data: onCallData,


    error: onCallError,


  } =


    await supabase


      .from('on_call_assignments')


      .select(`


        id,


        employee_id,


        post_id,


        daily_rate,


        started_on,


        ended_on


      `)


      .lte(


        'started_on',


        monthEnd.value


      )


      .or(


        `ended_on.is.null,ended_on.gte.${monthStart.value}`


      )


  if (onCallError) {


    console.error(onCallError)


    errorMessage.value =


      'Impossible de charger les astreintes.'


    loading.value = false


    return


  }


  onCallAssignments.value =


    (onCallData ?? []).map(


      (assignment: any) => ({


        ...assignment,


        daily_rate:


          Number(


            assignment.daily_rate ?? 0


          ),


      })


    ) as OnCallAssignment[]


  const {


    data: punchData,


    error: punchError,


  } =


    await supabase


      .from('punches')


      .select(`


        id,


        employee_id,


        post_id,


        vacation_type,


        work_date,


        scheduled_time,


        punched_at,


        applied_rate,


        status,


        post:posts (


          id,


          service_type,


          site_name,


          base_rate,
          active,
          dynamic_config,
          working_days,
          vacation_count,
          first_vacation_time,
          second_vacation_time,
          closing_time


        )


      `)


      .gte(


        'work_date',


        monthStart.value


      )


      .lte(


        'work_date',


        monthEnd.value


      )


      .order(


        'work_date',


        { ascending: false }


      )


      .order(


        'punched_at',


        { ascending: false }


      )


  if (punchError) {


    console.error(punchError)


    errorMessage.value =


      'Impossible de charger les pointages.'


    loading.value = false


    return


  }


  punches.value =


    (punchData ?? [])


      .map((punch: any) => {


        const post =


          Array.isArray(punch.post)


            ? punch.post[0]


            : punch.post


        return {


          ...punch,


          applied_rate:


            Number(


              punch.applied_rate ?? 0


            ),


          status:


            punch.status === 'contested'


              ? 'contested'


              : 'validated',


          post: post


            ? {


                ...post,


                base_rate:


                  Number(


                    post.base_rate ?? 0


                  ),


              }


            : null,


        }


      })


      .filter(


        (punch: any) =>


          punch.post !== null


      ) as Punch[]


  const {
    data: extraHoursData,
    error: extraHoursError,
  } = await supabase
    .from('extra_hours')
    .select('id, employee_id, work_date, hours, hourly_rate, amount, reason, created_at')
    .gte('work_date', monthStart.value)
    .lte('work_date', monthEnd.value)
    .order('work_date', { ascending: false })

  if (extraHoursError) {
    console.error(extraHoursError)
    errorMessage.value = 'Impossible de charger les heures supplémentaires.'
    loading.value = false
    return
  }

  extraHours.value = (extraHoursData ?? []).map((item: any) => ({
    ...item,
    hours: Number(item.hours ?? 0),
    hourly_rate: Number(item.hourly_rate ?? 0),
    amount: Number(item.amount ?? 0),
  })) as ExtraHour[]

  loading.value = false


}


const dateToUtc = (date: string) => {


  const [year, month, day] =


    date.split('-').map(Number)


  return new Date(


    Date.UTC(year, month - 1, day)


  )


}


const formatUtcDate = (date: Date) => {


  return date.toISOString().slice(0, 10)


}


/* ASTREINTE AUTOMATIQUE */


const onCallPunches =


  computed<Punch[]>(() => {


    const result: Punch[] = []


    const todayDate = today.value


    for (


      const assignment


      of onCallAssignments.value


    ) {


      const post =


        posts.value.find(


          item =>


            item.id === assignment.post_id


        )


      if (!post) continue


      const start =


        assignment.started_on >


        monthStart.value


          ? assignment.started_on


          : monthStart.value


      const assignmentEnd =


        assignment.ended_on ??


        todayDate


      let end =


        assignmentEnd <


        monthEnd.value


          ? assignmentEnd


          : monthEnd.value


      if (end > todayDate) {


        end = todayDate


      }


      if (start > end) continue


      const current =


        dateToUtc(start)


      const last =


        dateToUtc(end)


      while (current <= last) {


        const workDate =


          formatUtcDate(current)


        result.push({


          id:


            `on-call-${assignment.id}-${workDate}`,


          employee_id:


            assignment.employee_id,


          post_id:


            assignment.post_id,


          vacation_type:


            'astreinte',


          work_date:


            workDate,


          scheduled_time:


            null,


          punched_at:


            `${workDate}T00:00:00+02:00`,


          applied_rate:


            assignment.daily_rate,


          status:


            'validated',


          post,


        })


        current.setUTCDate(


          current.getUTCDate() + 1


        )


      }


    }


    return result


  })


const filteredPunches =


  computed(() => {


    return [


      ...punches.value,


      ...onCallPunches.value,


    ].filter(punch => {


      if (


        selectedEmployeeId.value &&


        punch.employee_id !==


          selectedEmployeeId.value


      ) {


        return false


      }


      if (


        selectedPostId.value &&


        punch.post_id !==


          selectedPostId.value


      ) {


        return false


      }


      if (


        selectedStatus.value &&


        punch.status !==


          selectedStatus.value


      ) {


        return false


      }


      return true


    })


  })


const validFilteredPunches =


  computed(() => {


    return filteredPunches.value.filter(


      punch =>


        punch.status !== 'contested'


    )


  })


const filteredExtraHours = computed(() => {
  return extraHours.value.filter(item => {
    if (
      selectedEmployeeId.value &&
      item.employee_id !== selectedEmployeeId.value
    ) {
      return false
    }

    // Les heures supplémentaires n'ont ni poste ni statut.
    if (selectedPostId.value || selectedStatus.value) {
      return false
    }

    return true
  })
})

const extraHoursTotalAmount = computed(() => {
  return filteredExtraHours.value.reduce(
    (total, item) => total + Number(item.amount ?? 0),
    0
  )
})

const totalAmount = computed(() => {
  const vacationAmount = validFilteredPunches.value.reduce(
    (total, punch) =>
      total + Number(punch.applied_rate ?? 0),
    0
  )

  return vacationAmount + extraHoursTotalAmount.value
})


const employeeSummaries =


  computed(() => {


    return employees.value


      .map(employee => {


        const employeeExtraHours = filteredExtraHours.value.filter(
          item => item.employee_id === employee.id
        )


        const employeePunches =


          filteredPunches.value.filter(


            punch =>


              punch.employee_id ===


              employee.id


          )


        const validPunches =


          employeePunches.filter(


            punch =>


              punch.status !==


              'contested'


          )


        const normalPunches =


          validPunches.filter(


            punch =>


              punch.vacation_type !==


              'astreinte'


          )


        const onCall =


          validPunches.filter(


            punch =>


              punch.vacation_type ===


              'astreinte'


          )


        const todayNormal =


          normalPunches.filter(


            punch =>


              punch.work_date ===


              today.value


          ).length


        const todayOnCall =


          onCall.filter(


            punch =>


              punch.work_date ===


              today.value


          ).length


        const extraHoursAmount = employeeExtraHours.reduce(
          (sum, item) => sum + Number(item.amount ?? 0),
          0
        )


        const total =


          validPunches.reduce(


            (sum, punch) =>


              sum +


              Number(


                punch.applied_rate ?? 0


              ),


            0


          ) + extraHoursAmount


        const postNames =


          Array.from(


            new Set(


              employeePunches.map(


                punch =>


                  punch.post.service_type ===


                  'on_call'


                    ? 'Astreinte'


                    : `${serviceLabel(


                        punch.post.service_type


                      )} · ${punch.post.site_name}`


              )


            )


          )


        let todayLabel = '0 vac.'


        if (


          todayNormal > 0 &&


          todayOnCall > 0


        ) {


          todayLabel =


            `${todayNormal} vac. + ${todayOnCall} j. astreinte`


        } else if (todayNormal > 0) {


          todayLabel =


            `${todayNormal} vac.`


        } else if (todayOnCall > 0) {


          todayLabel =


            `${todayOnCall} j. astreinte`


        }


        const extraHoursCount = employeeExtraHours.reduce(
          (sum, item) => sum + Number(item.hours ?? 0),
          0
        )

        let monthLabel =
          `${normalPunches.length} vac.${extraHoursCount > 0 ? ` + ${formatHours(extraHoursCount)} sup.` : ''}`


        if (


          normalPunches.length > 0 &&


          onCall.length > 0


        ) {


          monthLabel =


            `${normalPunches.length} vac. + ${onCall.length} j. astreinte`


        } else if (


          normalPunches.length === 0 &&


          onCall.length > 0


        ) {


          monthLabel =


            `${onCall.length} j. astreinte`


        }


        return {


          id:


            employee.id,


          fullName:


            `${employee.first_name} ${employee.last_name}`,


          initial:


            employee.first_name


              .charAt(0)


              .toUpperCase() || '?',


          todayLabel,


          monthLabel,


          totalAmount:


            total,


          postNames:


            postNames.length


              ? postNames.join(' • ')


              : 'Aucun poste',


          punches:


            employeePunches,


          extraHours:
            employeeExtraHours,


        }


      })


      .filter(


        employee =>


          employee.punches.length > 0 ||
        employee.extraHours.length > 0


      )

      .filter(employee => {

        const search = employeeSearch.value

          .trim()

          .toLocaleLowerCase('fr-FR')



        if (!search) {

          return true

        }



        return employee.fullName

          .toLocaleLowerCase('fr-FR')

          .includes(search)

      })


  })


const toggleEmployee = (


  employeeId: string


) => {


  expandedEmployeeId.value =


    expandedEmployeeId.value ===


    employeeId


      ? null


      : employeeId


}


/* CONTESTER */


const contestPunch = (



  punch: Punch



) => {



  if (



    punch.status === 'contested' ||



    punch.vacation_type === 'astreinte'



  ) {



    return



  }


  punchToContest.value = punch



}


const closeContestModal = () => {



  if (contestingPunch.value) {



    return



  }


  punchToContest.value = null



}


const confirmContestPunch = async () => {



  const punch = punchToContest.value


  if (



    !punch ||



    punch.status === 'contested' ||



    punch.vacation_type === 'astreinte'



  ) {



    return



  }


  contestingPunch.value = true



  updatingPunchId.value = punch.id


  const { error } =



    await supabase



      .from('punches')



      .update({



        status: 'contested',



      })



      .eq('id', punch.id)


  contestingPunch.value = false



  updatingPunchId.value = null


  if (error) {



    console.error(error)


    window.alert(



      'Impossible de contester cette vacation.'



    )


    return



  }


  punch.status = 'contested'



  punchToContest.value = null



}


/* RÉTABLIR */


const restorePunch = async (


  punch: Punch


) => {


  const confirmed =


    window.confirm(


      `Rétablir la vacation ${vacationLabel(


        punch.vacation_type


      )} du ${formatDate(


        punch.work_date


      )} ?`


    )


  if (!confirmed) return


  updatingPunchId.value =


    punch.id


  const { error } =


    await supabase


      .from('punches')


      .update({


        status:


          'validated',


        anomaly_reason:


          null,


      })


      .eq(


        'id',


        punch.id


      )


  updatingPunchId.value =


    null


  if (error) {


    console.error(error)


    window.alert(


      'Impossible de rétablir cette vacation.'


    )


    return


  }


  punch.status =


    'validated'


}


/* SUPPRIMER APRÈS CONTESTATION */



const deletePunch = (punch: Punch) => {



  if (



    punch.status !== 'contested' ||



    punch.vacation_type === 'astreinte'



  ) {



    return



  }


  punchToDelete.value = punch



}


const closeDeleteModal = () => {



  if (deletingPunch.value) {



    return



  }


  punchToDelete.value = null



}


const confirmDeletePunch = async () => {



  const punch = punchToDelete.value


  if (



    !punch ||



    punch.status !== 'contested' ||



    punch.vacation_type === 'astreinte'



  ) {



    return



  }


  deletingPunch.value = true



  updatingPunchId.value = punch.id


  const { error } = await supabase



    .from('punches')



    .delete()



    .eq('id', punch.id)



    .eq('status', 'contested')


  deletingPunch.value = false



  updatingPunchId.value = null


  if (error) {



    console.error(error)



    errorMessage.value =



      'Impossible de supprimer cette vacation.'



    return



  }


  punches.value = punches.value.filter(



    item => item.id !== punch.id



  )


  punchToDelete.value = null



}


const serviceLabel = (


  service: ServiceType


) => {


  if (service === 'security') {


    return 'Sécurité'


  }


  if (service === 'cleaning') {


    return 'Ménage'


  }


  return 'Astreinte'


}


const vacationLabel = (


  vacation: VacationType


) => {


  if (vacation === 'midi') {


    return 'Midi'


  }


  if (vacation === 'soir') {


    return 'Soir'


  }


  if (vacation === 'astreinte') {


    return 'Astreinte'


  }


  return 'Journée'


}


const vacationIcon = (


  vacation: VacationType


) => {


  if (vacation === 'midi') {


    return '☀️'


  }


  if (vacation === 'soir') {


    return '🌙'


  }


  if (vacation === 'astreinte') {


    return '📞'


  }


  return '✨'


}


const statusLabel = (


  status: PunchStatus


) => {


  return status === 'contested'


    ? 'Contesté'


    : 'Validé'


}


const formatMoney = (


  value: number


) => {


  return new Intl.NumberFormat(


    'fr-FR',


    {


      style: 'currency',


      currency: 'EUR',


    }


  ).format(


    Number(value)


  )


}


const formatDate = (


  date: string


) => {


  const value =


    new Date(


      `${date}T12:00:00`


    )


  const formatted =


    new Intl.DateTimeFormat(


      'fr-FR',


      {


        weekday: 'short',


        day: 'numeric',


        month: 'short',


      }


    ).format(value)


  return (


    formatted


      .charAt(0)


      .toUpperCase() +


    formatted.slice(1)


  )


}


const formatScheduledTime = (


  time: string


) => {


  return time


    .slice(0, 5)


    .replace(':', 'h')


}


const formatHours = (value: number | null) => {
  const hours = Number(value || 0)
  return `${new Intl.NumberFormat('fr-FR', {
    maximumFractionDigits: 2,
  }).format(hours)} h`
}


const formatPunchTime = (


  timestamp: string


) => {


  return new Intl.DateTimeFormat(


    'fr-FR',


    {


      hour: '2-digit',


      minute: '2-digit',


      hour12: false,


      timeZone: 'Europe/Paris',


    }


  )


    .format(


      new Date(timestamp)


    )


    .replace(':', 'h')


}


watch(


  selectedMonth,


  async () => {


    expandedEmployeeId.value =


      null


    await loadData()


  }


)


onMounted(async () => {


  await loadData()


})


</script>


<style scoped>


* {


  box-sizing: border-box;


}


.admin-hours-page {


  min-height: 100vh;


  padding: 28px 18px 120px;


  background: #f7f1ec;


  color: #1d2c27;


}


.page-shell {


  width: 100%;


  max-width: 560px;


  margin: 0 auto;


}


/* HEADER */


.topbar {


  display: flex;


  flex-direction: column;


  gap: 15px;


  margin-bottom: 20px;


}


.eyebrow,


.small-eyebrow {


  margin: 0 0 5px;


  color: #9b8174;


  font-size: 10px;


  font-weight: 700;


  text-transform: uppercase;


  letter-spacing: 1.2px;


}


h1 {


  margin: 0;


  color: #17372f;


  font-family: Georgia, 'Times New Roman', serif;


  font-size: 30px;


  font-weight: 400;


}


.subtitle {


  margin: 7px 0 0;


  color: #7d7874;


  font-size: 12px;


  line-height: 1.4;


}


.add-button {


  width: 100%;


  min-height: 50px;


  border: 0;


  border-radius: 16px;


  background: #c66b50;


  color: white;


  font: inherit;


  font-size: 13px;


  font-weight: 700;


  cursor: pointer;


}


/* AJOUT */


.add-card {


  margin-bottom: 18px;


  padding: 20px;


  border: 1px solid #e6ddd7;


  border-radius: 24px;


  background: white;


}


.add-header {


  display: flex;


  align-items: flex-start;


  justify-content: space-between;


}


.add-header h2 {


  margin: 0;


  color: #17372f;


  font-family: Georgia, 'Times New Roman', serif;


  font-size: 22px;


  font-weight: 400;


}


.close-button {


  width: 34px;


  height: 34px;


  border: 0;


  border-radius: 50%;


  background: #f5efeb;


  color: #17372f;


  font-size: 21px;


  cursor: pointer;


}


.add-description {


  margin: 8px 0 20px;


  color: #8d8580;


  font-size: 11px;


}


.form-field {


  display: flex;


  flex-direction: column;


  gap: 7px;


  margin-top: 15px;


}


.form-field label {


  color: #17372f;


  font-size: 11px;


  font-weight: 700;


}


.form-field select,


.form-field input {


  width: 100%;


  min-height: 50px;


  padding: 0 13px;


  border: 1px solid #e5ddd8;


  border-radius: 14px;


  outline: none;


  background: #faf7f4;


  color: #17372f;


  font: inherit;


  font-size: 12px;


}


.field-help {


  margin: 2px 0 0;


  font-size: 10px;


}


.error-text {


  color: #a84f40;


}


/* CHOIX VACATION */


.vacation-selector {


  display: grid;


  grid-template-columns: repeat(2, 1fr);


  gap: 10px;


}


.vacation-choice {


  display: flex;


  align-items: center;


  gap: 10px;


  min-height: 68px;


  padding: 12px;


  border: 1px solid #e5ddd8;


  border-radius: 16px;


  background: #faf7f4;


  color: #17372f;


  text-align: left;


  cursor: pointer;


}


.vacation-choice.active {


  border-color: #17372f;


  background: #e8efeb;


}


.choice-icon {


  font-size: 20px;


}


.vacation-choice strong,


.vacation-choice small {


  display: block;


}


.vacation-choice strong {


  font-size: 12px;


}


.vacation-choice small {


  margin-top: 3px;


  color: #8c837e;


  font-size: 10px;


}


/* MÉNAGE */


.cleaning-info {


  display: flex;


  align-items: center;


  gap: 11px;


  margin-top: 15px;


  padding: 14px;


  border-radius: 16px;


  background: #f5efeb;


}


.cleaning-icon {


  font-size: 22px;


}


.cleaning-info span,


.cleaning-info strong {


  display: block;


}


.cleaning-info span {


  margin-bottom: 3px;


  color: #8d8580;


  font-size: 9px;


}


.cleaning-info strong {


  color: #17372f;


  font-size: 12px;


}


/* RÉCAP AJOUT */


.add-summary {


  display: grid;


  grid-template-columns: 1fr auto;


  gap: 15px;


  margin-top: 18px;


  padding: 14px;


  border-radius: 16px;


  background: #17372f;


  color: white;


}


.add-summary span,


.add-summary strong {


  display: block;


}


.add-summary span {


  margin-bottom: 4px;


  font-size: 9px;


  opacity: 0.65;


}


.add-summary strong {


  font-size: 11px;


}


.add-summary div:last-child {


  text-align: right;


}


.form-message {


  margin: 14px 0 0;


  padding: 11px 13px;


  border-radius: 13px;


  font-size: 11px;


}


.error-message {


  background: #f9e7e3;


  color: #a84f40;


}


.success-message {


  background: #e7f1eb;


  color: #31594c;


}


.form-actions {


  display: grid;


  grid-template-columns: 1fr 1.4fr;


  gap: 10px;


  margin-top: 18px;


}


.cancel-button,


.save-button {


  min-height: 48px;


  border: 0;


  border-radius: 14px;


  font: inherit;


  font-size: 11px;


  font-weight: 700;


  cursor: pointer;


}


.cancel-button {


  background: #f1ebe7;


  color: #665d58;


}


.save-button {


  background: #17372f;


  color: white;


}


.save-button:disabled {


  opacity: 0.6;


  cursor: wait;


}


/* RÉSUMÉ */


.global-summary {


  display: grid;


  grid-template-columns: repeat(2, 1fr);


  margin-bottom: 15px;


  overflow: hidden;


  border-radius: 20px;


  background: #17372f;


  color: white;


}


.global-summary div {


  padding: 17px 14px;


}


.global-summary div + div {


  border-left: 1px solid rgba(255, 255, 255, 0.14);


}


.global-summary span {


  display: block;


  margin-bottom: 5px;


  font-size: 9px;


  opacity: 0.65;


}


.global-summary strong {


  font-size: 16px;


}


/* RECHERCHE EMPLOYÉ */



.employee-search-card {

  margin-bottom: 16px;

}



.employee-search-box {

  position: relative;

  display: flex;

  align-items: center;

}



.employee-search-box input {

  width: 100%;

  min-height: 46px;

  padding: 0 42px;

  border: 1px solid #e5ddd8;

  border-radius: 15px;

  outline: none;

  background: #ffffff;

  color: #17372f;

  font: inherit;

  font-size: 11px;

  box-shadow: 0 5px 18px rgba(23, 55, 47, 0.04);

  transition: border-color 0.2s ease, box-shadow 0.2s ease;

}



.employee-search-box input::placeholder {

  color: #a49c96;

}



.employee-search-box input:focus {

  border-color: #31594c;

  box-shadow: 0 0 0 3px rgba(49, 89, 76, 0.08);

}



.employee-search-icon {

  position: absolute;

  left: 15px;

  z-index: 1;

  color: #31594c;

  font-size: 18px;

  line-height: 1;

  pointer-events: none;

}



.employee-search-clear {

  position: absolute;

  right: 10px;

  width: 28px;

  height: 28px;

  display: grid;

  place-items: center;

  padding: 0;

  border: 0;

  border-radius: 50%;

  background: #f3ede9;

  color: #817872;

  font: inherit;

  font-size: 17px;

  cursor: pointer;

}



.employee-search-clear:hover {

  background: #eae2dd;

  color: #17372f;

}



/* FILTRES */


.filters-card {


  display: grid;


  grid-template-columns: repeat(2, 1fr);


  gap: 12px;


  margin-bottom: 16px;


  padding: 16px;


  border: 1px solid #ebe4df;


  border-radius: 20px;


  background: white;


}


.filter-field {


  display: flex;


  flex-direction: column;


}


.filter-field label {


  margin-bottom: 6px;


  color: #17372f;


  font-size: 10px;


  font-weight: 700;


}


.filter-field input,


.filter-field select {


  width: 90%;


  min-height: 44px;


  padding: 0 11px;


  border: 1px solid #e5ddd8;


  border-radius: 12px;


  background: #faf7f4;


  color: #17372f;


  font: inherit;


  font-size: 11px;


}

#month {
  width: 230px;
}

@media (max-width: 480px) {
  #month {
    width: 100%;
  }
}

/* ÉTATS */


.state-card {


  padding: 20px;


  border: 1px solid #ebe4df;


  border-radius: 20px;


  background: white;


  color: #7d7874;


  font-size: 12px;


}


.state-card.error {


  background: #f9e7e3;


  color: #a84f40;


}


/* EMPLOYÉS */


.employee-list {


  display: flex;


  flex-direction: column;


  gap: 13px;


}


.employee-card {


  overflow: hidden;


  border: 1px solid #ebe4df;


  border-radius: 23px;


  background: white;


}


.employee-summary {


  width: 100%;


  display: flex;


  flex-direction: column;


  gap: 14px;


  padding: 17px;


  border: none;


  background: transparent;


  text-align: left;


  font-family: inherit;


  cursor: pointer;


}


.employee-main {


  display: flex;


  align-items: center;


  gap: 11px;


}


.avatar {


  width: 40px;


  height: 40px;


  flex-shrink: 0;


  display: grid;


  place-items: center;


  border-radius: 50%;


  background: #17372f;


  color: white;


  font-size: 15px;


  font-weight: 700;


}


.employee-identity {


  min-width: 0;


}


.employee-main h2 {


  margin: 0;


  color: #17372f;


  font-size: 15px;


}


.employee-main p {


  margin: 3px 0 0;


  color: #918984;


  font-size: 9px;


  line-height: 1.4;


}


.employee-stats {


  display: grid;


  grid-template-columns: repeat(3, 1fr);


  gap: 7px;


}


.employee-stats div {


  padding: 10px 8px;


  border-radius: 13px;


  background: #f8f3ef;


}


.employee-stats span {


  display: block;


  margin-bottom: 4px;


  color: #9b938d;


  font-size: 8px;


}


.employee-stats strong {


  color: #17372f;


  font-size: 10px;


}


.arrow {


  align-self: center;


  color: #9b938d;


  font-size: 14px;


}


/* DÉTAILS */


.details {


  padding: 0 13px 13px;


}


.punch-row {


  margin-top: 10px;


  padding: 15px;


  border: 1px solid #eee5df;


  border-radius: 18px;


  background: #fcfaf8;


}


.punch-row.contested {


  border-color: #e5b8ae;


  background: #fff5f3;


}


.punch-top {


  display: flex;


  justify-content: space-between;


  gap: 12px;


}


.punch-date {


  display: block;


  color: #17372f;


  font-size: 12px;


}


.punch-post {


  display: block;


  margin-top: 3px;


  color: #918984;


  font-size: 9px;


}


.status-badge {


  height: fit-content;


  padding: 5px 8px;


  border-radius: 20px;


  font-size: 8px;


  font-weight: 700;


}


.status-badge.validated {


  background: #e4efe8;


  color: #31594c;


}


.status-badge.contested {


  background: #f5d8d2;


  color: #a84f40;


}


.vacation-line {


  display: flex;


  align-items: center;


  justify-content: space-between;


  gap: 12px;


  margin-top: 14px;


}


.vacation-name {


  display: flex;


  align-items: center;


  gap: 9px;


}


.vacation-icon {


  font-size: 18px;


}


.vacation-name span:not(.vacation-icon) {


  display: block;


  color: #9b938d;


  font-size: 8px;


}


.vacation-name strong {


  display: block;


  margin-top: 2px;


  color: #17372f;


  font-size: 11px;


}


.rate {


  color: #17372f;


  font-size: 13px;


}


.rate.crossed {


  color: #a84f40;


  text-decoration: line-through;


}


.time-grid {


  display: grid;


  grid-template-columns: repeat(2, 1fr);


  gap: 8px;


  margin-top: 13px;


}


.time-grid div {


  padding: 10px;


  border-radius: 12px;


  background: #f3eeea;


}


.time-grid span,


.time-grid strong {


  display: block;


}


.time-grid span {


  margin-bottom: 3px;


  color: #9b938d;


  font-size: 8px;


}


.time-grid strong {


  color: #17372f;


  font-size: 10px;


}


/* CONTESTATION */


.contested-message {


  margin-top: 11px;


  padding: 10px;


  border-radius: 12px;


  background: #f7dfda;


  color: #9c4f43;


  font-size: 9px;


}


.contested-message-icon {


  display: none;


}


.contested-message strong {


  display: block;


  margin-bottom: 2px;


  color: #9c4f43;


  font-size: 9px;


}


.contested-message p {


  margin: 0;


  color: #9c4f43;


  font-size: 9px;


}


/* ACTIONS */


.punch-actions {


  margin-top: 12px;


}


.contest-button,


.restore-button {


  width: 100%;


  min-height: 40px;


  border-radius: 12px;


  font: inherit;


  font-size: 10px;


  font-weight: 700;


  cursor: pointer;


}


.contest-button {


  border: 1px solid #e1b0a6;


  background: transparent;


  color: #a84f40;


}


.restore-button {


  border: 0;


  background: #17372f;


  color: white;


}


.contest-button:disabled,


.restore-button:disabled {


  opacity: 0.55;


  cursor: wait;


}


/* NOUVEAU : RÉTABLIR + SUPPRIMER */


.contested-actions {


  width: 100%;


  display: grid;


  grid-template-columns: 1fr 1fr;


  gap: 8px;


}


.contested-actions .restore-button {


  width: 100%;


}


.delete-button {


  width: 100%;


  min-height: 40px;


  display: flex;


  align-items: center;


  justify-content: center;


  gap: 6px;


  border: 1px solid #e1b0a6;


  border-radius: 12px;


  background: #fff5f3;


  color: #a84f40;


  font: inherit;


  font-size: 10px;


  font-weight: 700;


  cursor: pointer;


}


.delete-button:hover {


  background: #f7dfda;


}


.delete-button:disabled {


  opacity: 0.55;


  cursor: wait;


}


.trash-icon {


  font-size: 13px;


  line-height: 1;


}


/* POPUP SUPPRESSION */


.delete-modal-overlay {



  position: fixed;



  inset: 0;



  z-index: 9999;



  display: flex;



  align-items: center;



  justify-content: center;



  padding: 20px;



  background: rgba(23, 55, 47, 0.42);



  backdrop-filter: blur(4px);



  -webkit-backdrop-filter: blur(4px);



}


.delete-modal {



  width: 100%;



  max-width: 390px;



  padding: 25px;



  border: 1px solid #eadfd8;



  border-radius: 26px;



  background: #ffffff;



  box-shadow: 0 24px 70px rgba(23, 55, 47, 0.2);



  text-align: center;



}


.delete-modal-icon {



  width: 54px;



  height: 54px;



  display: grid;



  place-items: center;



  margin: 0 auto 14px;



  border-radius: 17px;



  background: #f7dfda;



  color: #a84f40;



  font-size: 22px;



  font-weight: 700;



}


.delete-modal-eyebrow {



  margin: 0 0 5px;



  color: #b46c55;



  font-size: 9px;



  font-weight: 800;



  text-transform: uppercase;



  letter-spacing: 1.2px;



}


.delete-modal h2 {



  margin: 0;



  color: #17372f;



  font-family: Georgia, 'Times New Roman', serif;



  font-size: 23px;



  font-weight: 400;



}


.delete-modal-description {



  max-width: 290px;



  margin: 9px auto 18px;



  color: #8d8580;



  font-size: 10px;



  line-height: 1.5;



}


.delete-modal-info {



  display: grid;



  grid-template-columns: repeat(3, 1fr);



  gap: 7px;



  padding: 8px;



  border-radius: 16px;



  background: #f7f1ec;



  text-align: left;



}


.delete-modal-info div {



  min-width: 0;



  padding: 8px;



}


.delete-modal-info span {



  display: block;



  margin-bottom: 4px;



  color: #9b938d;



  font-size: 8px;



}


.delete-modal-info strong {



  display: block;



  overflow: hidden;



  color: #17372f;



  font-size: 10px;



  text-overflow: ellipsis;



}


.delete-modal-warning {



  display: flex;



  flex-direction: column;



  gap: 3px;



  margin-top: 13px;



  padding: 11px 12px;



  border-radius: 12px;



  background: #fff5f3;



  color: #a84f40;



  font-size: 9px;



  line-height: 1.4;



}


.delete-modal-warning strong {



  font-size: 9px;



}


.delete-modal-actions {



  display: grid;



  grid-template-columns: 1fr 1fr;



  gap: 9px;



  margin-top: 17px;



}


.modal-cancel-button,



.modal-delete-button,



.modal-contest-button {



  min-height: 44px;



  border-radius: 13px;



  font: inherit;



  font-size: 10px;



  font-weight: 700;



  cursor: pointer;



}


.modal-cancel-button {



  border: 0;



  background: #f1ebe7;



  color: #665d58;



}


.modal-delete-button {



  border: 0;



  background: #a84f40;



  color: #ffffff;



}


.modal-contest-button {



  border: 0;



  background: #a84f40;



  color: #ffffff;



}


.contest-modal-icon {



  background: #f7dfda;



  color: #a84f40;



}


.contest-modal-warning {



  background: #fff5f3;



  color: #a84f40;



}


.modal-cancel-button:hover {



  background: #e9e1dc;



}


.modal-delete-button:hover,



.modal-contest-button:hover {



  background: #934336;



}


.modal-cancel-button:disabled,



.modal-delete-button:disabled,



.modal-contest-button:disabled {



  opacity: 0.55;



  cursor: wait;



}


/* MOBILE */


@media (max-width: 480px) {


  .admin-hours-page {


    padding: 22px 14px 115px;


  }


  .filters-card {


    grid-template-columns: 1fr;


  }


  .add-card {


    padding: 17px;


  }


  .vacation-selector {


    grid-template-columns: 1fr 1fr;


  }


  .employee-stats {


    grid-template-columns: repeat(3, 1fr);


  }


  .contested-actions {


    grid-template-columns: 1fr 1fr;


  }


}



.employee-search-box input::-webkit-search-cancel-button {

  display: none;

  -webkit-appearance: none;

}


/* HEURES SUPPLÉMENTAIRES */

.overtime-button {
  width: 100%;
  min-height: 48px;
  border: 1px solid #c66b50;
  border-radius: 16px;
  background: #fff8f5;
  color: #b45d45;
  font: inherit;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
}

.overtime-button:hover {
  background: #f8e9e3;
}

.overtime-card {
  border-color: #ead5cc;
}

.overtime-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.form-field textarea {
  width: 100%;
  resize: vertical;
  min-height: 82px;
  padding: 12px;
  border: 1px solid #e5ddd8;
  border-radius: 13px;
  outline: none;
  background: #fff;
  color: #17372f;
  font: inherit;
  font-size: 12px;
}

.form-field textarea:focus {
  border-color: #31594c;
  box-shadow: 0 0 0 3px rgba(49, 89, 76, .08);
}

.overtime-row {
  border-color: #ead5cc;
  background: #fffaf8;
}

.overtime-detail {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 8px;
  margin-top: 10px;
}

.overtime-detail > div {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 9px 10px;
  border-radius: 10px;
  background: #f8f1ed;
}

.overtime-detail span {
  color: #8d8580;
  font-size: 8px;
}

.overtime-detail strong {
  color: #17372f;
  font-size: 9px;
  overflow-wrap: anywhere;
}

@media (max-width: 480px) {
  .overtime-grid,
  .overtime-detail {
    grid-template-columns: 1fr;
  }
}



.extra-hour-row {
  border-color: #d8e6de;
  background: #f5f9f7;
}

.extra-hour-reason {
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid #e7eeea;
}

.extra-hour-reason span {
  display: block;
  color: #9b938d;
  font-size: 8px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.extra-hour-reason strong {
  display: block;
  margin-top: 3px;
  color: #17372f;
  font-size: 11px;
  font-weight: 600;
}

/* =========================
   MONTANT À PAYER
   ========================= */

/* MONTANT À PAYER */

.employee-stats .employee-amount-card {
  background: #173f37 !important;
  border: 1px solid #173f37 !important;
  border-radius: 14px;
  padding: 10px 13px;
  min-width: 110px;

  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;

  text-align: left;
  box-shadow: 0 4px 12px rgba(23, 63, 55, 0.22);
}

.employee-amount-card span {
  color: #cfe2dc;
  font-size: 8px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.7px;
}

.employee-amount-card .employee-amount-value {
  margin-top: 3px;
  color: #ffffff !important;
  font-size: 18px !important;
  font-weight: 800 !important;
  line-height: 1.1;
  white-space: nowrap;
}

.employee-amount-card small {
  margin-top: 3px;
  color: #d9e8e3;
  font-size: 8px;
  font-weight: 500;
}

.employee-stats > div:not(.employee-amount-card) {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: flex-start;
  text-align: left;
}

/* Aujourd'hui / Ce mois */
.employee-stats > div:not(.employee-amount-card) span {
  font-size: 9px !important;
  text-align: left;
}

/* 1 vac. / 6 vac. */
.employee-stats > div:not(.employee-amount-card) strong {
  width: 100%;
  margin-top: 7px;
  text-align: center;

  font-size: 15px !important;
  font-weight: 800 !important;
  color: #17372f;
}
.employee-stats > div:not(.employee-amount-card) span {
  font-size: 10px !important;
}

.employee-stats > div:not(.employee-amount-card) strong {
  font-size: 14px !important;
  font-weight: 700 !important;
}


</style>